# Cómo se compilan las bibliotecas de sherpa-onnx 1.12.14 incluidas en AlkiBook 1.0.0 a 1.3.0 (1.0.0 a 1.0.3 sin verificar)

> **BORRADOR PRIVADO. No publicado.**

AlkiBook no compiló estas bibliotecas: usó el AAR oficial que publica el proyecto sherpa-onnx en su versión v1.12.14. Estas instrucciones describen cómo lo compila ese proyecto, según los scripts de la etiqueta `v1.12.14` incluidos en `fuentes/sherpa-onnx/` (`build-android-arm64-v8a.sh`, `build-android-armv7-eabi.sh` y `.github/workflows/android.yaml`).

No se comprobó que una compilación nueva produzca archivos idénticos byte a byte a los distribuidos. Eso depende también de la versión exacta del compilador y de la máquina.

## 1. Qué hace falta

- Linux con CMake 3.13 o posterior, `make` y `unzip`.
- **Android NDK r28c** (28.2.13676358). Es la versión que figura en la nota `.note.android.ident` de las bibliotecas distribuidas, con nivel de API 21.
- Para armar el AAR: JDK 21 y el Gradle que trae `android/SherpaOnnxAar` (el script `gradlew`).

## 2. Preparar el código sin descargar nada

1. Comprueba las huellas: `sha256sum -c SHA256SUMS.txt` desde la carpeta del paquete.
2. Descomprime `fuentes/sherpa-onnx/sherpa-onnx-v1.12.14-26aa2fa9.tar.gz`. Se crea la carpeta `sherpa-onnx-1.12.14/`.
3. Copia todos los archivos de `fuentes/dependencias/` **sin descomprimirlos** dentro de `sherpa-onnx-1.12.14/`. Cada archivo `cmake/*.cmake` de sherpa-onnx (y `cmake/kissfft.cmake` de kaldi-native-fbank) busca primero su archivo con ese mismo nombre en la carpeta principal del código y comprueba la misma huella SHA-256 de `SHA256SUMS.txt`. Así la compilación usa exactamente estas versiones.
4. ONNX Runtime: crea `sherpa-onnx-1.12.14/build-android-arm64-v8a/1.17.1/` y descomprime ahí `fuentes/onnxruntime/onnxruntime-android-1.17.1.zip`. Repite con `build-android-armv7-eabi/1.17.1/`. El script usa esos archivos si ya están, y si no los descarga del mismo origen.

## 3. Compilar las bibliotecas nativas

Desde `sherpa-onnx-1.12.14/`:

```
export ANDROID_NDK=/ruta/al/android-ndk-r28c
export SHERPA_ONNX_ENABLE_C_API=ON
./build-android-arm64-v8a.sh
./build-android-armv7-eabi.sh
```

Con los valores por defecto del script: bibliotecas compartidas, síntesis de voz y diarización activadas, sin programas de ejemplo ni pruebas, `CMAKE_BUILD_TYPE=Release` y `ANDROID_PLATFORM=android-21`. eSpeak NG y piper-phonemize se compilan como bibliotecas estáticas dentro de `libsherpa-onnx-jni.so` y `libsherpa-onnx-c-api.so` (`cmake/espeak-ng-for-piper.cmake` y `cmake/piper-phonemize.cmake`), sin sus programas ni pruebas (`BUILD_ESPEAK_NG_EXE=OFF`, `BUILD_ESPEAK_NG_TESTS=OFF`, `BUILD_PIPER_PHONMIZE_EXE=OFF`, `BUILD_PIPER_PHONMIZE_TESTS=OFF`).

Las bibliotecas quedan en `build-android-arm64-v8a/install/lib/` y `build-android-armv7-eabi/install/lib/`.

## 4. Armar el AAR

Según `.github/workflows/android.yaml` (trabajo `build-android-aar`):

1. Copia las bibliotecas de cada arquitectura a `android/SherpaOnnxAar/sherpa_onnx/src/main/jniLibs/<arquitectura>/`.
2. En `android/SherpaOnnxAar/`, ejecuta `./gradlew :sherpa_onnx:assembleRelease`.
3. El resultado es `sherpa_onnx/build/outputs/aar/sherpa_onnx-release.aar`, que el proyecto publica como `sherpa-onnx-1.12.14.aar`.

## 5. Datos `espeak-ng-data`

Son diccionarios y datos fonéticos compilados a partir de las carpetas `dictsource/` y `phsource/` del código de eSpeak NG (`fuentes/dependencias/espeak-ng-f6fed6c5….zip`). Las instrucciones para compilarlos están en `docs/building.md` de ese mismo código.

Comprobación hecha por Alkimia el 26-12-2026 sobre el paquete firmado de AlkiBook 1.3.0 (versionCode 20): contiene 355 archivos `espeak-ng-data`, con los mismos nombres que el manifiesto del paquete público de sherpa-onnx. 146 son idénticos byte a byte; 207 son idénticos salvo los finales de línea (texto con CRLF en lugar de LF, efecto de la compilación en Windows); y 2 (`cmn_dict` y `ru_dict`) son en 1.3.0 punteros de Git LFS de 132 bytes y no los diccionarios completos (no se usan para español). Su código fuente son las carpetas `dictsource/` y `phsource/` de eSpeak NG.

## 6. ONNX Runtime

`libonnxruntime.so` es una biblioteca aparte (MIT), que no contiene eSpeak NG. El paquete compilado que usa el script está en `fuentes/onnxruntime/`. Su código fuente es la etiqueta `v1.17.1` de `github.com/microsoft/onnxruntime` (commit `8f5c79cb63f09ef1302e85081093a3fe4da1bc7d`). Sus propias dependencias de compilación están fijadas en `cmake/deps.txt` de ese código.
