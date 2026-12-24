# Parches ARMv7 (32 bits) para Golden Balloon V4.9

Esta build parte del commit `cf801eed468c72cc543b46fb26dffa174b16f655` de [`cristhiantey/goldenballoon-android-arm64`](https://github.com/cristhiantey/goldenballoon-android-arm64) (V4.9, versionCode 40900). Los parches se aplican en tiempo de compilación desde `.github/workflows/build-armv7.yml`, con comprobaciones que **detienen el flujo si el texto a modificar ya no coincide** con el código (así un cambio del proyecto original no produce un APK silenciosamente distinto).

## Síntoma y método

En un Xiaomi Redmi 9A (MT6762, Cortex-A53 en modo 32 bits, PowerVR GE8320, Android 10) la build `armeabi-v7a` original iba a ~0,8 FPS (`rateMilliHz=816` en `[GL-BACKPRESSURE]`), con audio lento y rectángulos grises en lugar de texturas.

Se instrumentó el motor (perfilador de muestreo con `pthread_kill` + `dladdr`, tiempos por fase, volcado de listas) y se iteró con los registros del propio lanzador.

## Causas y arreglos

### 1. Listas de display vacías recorridas hasta el límite (causa principal del ~1 FPS)

`dkr_run_dl`, `dkr_scan_overlay_order` y `dkr_scan_future_deformations` (`platform/fast3d/gfx_pc_dkr.c`) tienen un tope de 4 000 000 comandos. Ante una lista de ceros no terminaba hasta agotar el tope (~32 MB de memoria por lista); `dkr_scan_overlay_order` además salía sin mensaje. Perfil: `dkr_scan_overlay_order` ≈ 91 % de la CPU del hilo principal, `main_game_loop` ≈ 610 ms por vuelta.

**Arreglo:** si hay más de 4096 comandos consecutivos con `w0 == 0 && w1 == 0`, se corta. Resultado: `main_game_loop` pasa de ~680 ms a ~33 ms (tope de 30 FPS). Los mensajes `[DL]` se limitan (primeros 60, luego 1 de cada 600).

### 2. Resolución de tokens de puntero en ILP32 (causa de las texturas y listas ausentes)

El juego escribe punteros de display lists como `(u32)ptr` **sin voltear** en unos sitios y como `ptr ^ 0x80000000` (`OS_K0_TO_PHYSICAL`) en otros. En 64 bits un registro (`gfx_ptr`) desambigua; en ILP32 `dkr_resolve` clasificaba por valor y fallaba en Android, donde heap y bibliotecas pueden estar por encima de 2 GiB. Síntomas: `G_MOVEMEM` sin resolver y listas apuntando a memoria cero (rectángulos grises).

**Arreglo (solo `UINTPTR_MAX == UINT32_MAX && __ANDROID__`):** cuando el alias crudo y el volteado existen ambos en memoria, se elige por tipo de región leído de `/proc/self/maps` (memoria nativa gana a Java/ART: `dalvik`, `.art`, `.oat`, `.vdex`, `.dex`, `.apk`, `.jar`, `/framework/`); en empate, el volteado estándar. La tabla incluye permisos, se relee cada ~2 s o cuando una decisión podría depender de una región nueva, y cuesta ~27 ns por consulta sin llamadas al sistema. Un respaldo en `G_DL` usa el valor crudo si la lista volteada está vacía y la cruda no. Las primeras 24 decisiones ambiguas se registran como `[RES32]` (máximo 24 líneas por sesión, también en la build final) y el respaldo de `G_DL` como `[DL-ALT]` (máximo 16).

### 3. Descompresión (`game/src/gzip.c`)

`hasm_native/inflate_native.c` decodifica DEFLATE bit a bit con estado global; es muy lento en 32 bits. Se usa `libz.so` del sistema (cargada con `dlopen`) para el flujo completo; si algo falla, el estado compartido no se toca y se usa el decodificador original. Probado con 1,5 MB: salida idéntica byte a byte.

### 4. Opciones de compilación

`-mfpu=neon -O3` y `ANDROID_ARM_NEON=ON` para `armeabi-v7a` (antes VFP escalar). Se mantiene `-ffp-contract=off`.

### 5. Arreglos de compilación

- `DOWNLOAD_EXTRACT_TIMESTAMP` (CMake ≥ 3.24) en `cmake/gb_legacy_delta.cmake`; CMake 3.22 lo trataba como parte del hash.
- `xdelta3-fgk.h` llama a funciones del codificador que no existen con `XD3_ENCODER=0`; el clang del NDK 28 lo trata como error. Se añade `-Wno-implicit-function-declaration` a `GoldenBalloonXDelta` (la ruta no se usa; el compilador la descarta).
- Falta `@drawable/ic_launcher` en el repositorio: se genera un vector simple.

## Resultado medido (Redmi 9A, perfil "Gráficos para gama baja", ROM US 1.1)

| | Original | Final |
|---|---|---|
| `rateMilliHz` | 816 | ~27 400 |
| `main_game_loop` (media) | ~610 ms | ~33 ms |
| p95 | — | ~38 ms |

## Intento descartado: búfer circular de vértices

Se probó sustituir `glBufferData` por lote por un anillo de 4 MB con `glBufferSubData` para reducir `ioctl`/`munmap` del driver PowerVR. **Empeoró el rendimiento** (26,7 → 6,75 FPS; recorrido gráfico 25 → 136 ms de media), probablemente porque el driver copia el búfer al escribir mientras la GPU aún lo lee. Se retiró. Se deja constancia para no repetirlo en esta GPU.

## Límites conocidos

- En escenas pesadas, ~70 % del tiempo del hilo principal está en llamadas al sistema y al driver de la GPU (`ioctl`, `syscall`, `munmap`); reducirlo exigiría agrupar mejor las llamadas de dibujo.
- Compilar shaders al entrar en zonas nuevas produce tirones de ~100 ms (15 programas de 8-30 ms en una sesión). Una caché de binarios en disco ayudaría a partir del segundo arranque; no está hecha.
- Probado en un único dispositivo y con US 1.1.

## Reproducir la build

En GitHub → Actions → *Compilar Golden Balloon 32 bits (ARMv7)* → *Run workflow*. Casillas: `optimizar`, `arreglar_punteros`, `zlib_rapido`, `modo_release` (APK sin firmar y no depurable), `diagnostico` (apagada en la versión final). El artefacto incluye el APK sin firmar, `apksigner.jar` oficial y `FIRMAR.txt`.

## Para el proyecto original

Los arreglos 1, 2 y 5 no dependen de Android de 32 bits en concreto y pueden ser útiles upstream. Si se quiere proponerlos, conviene convertirlos en un *pull request* con los cambios aplicados directamente al código (el workflow los aplica con scripts de sustitución de texto).
