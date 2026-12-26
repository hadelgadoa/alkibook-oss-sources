# alkibook-oss-sources

## Código fuente de los componentes de terceros de AlkiBook 1.0.0 a 1.3.0

>  **Estado (26-dic-2026):** publicación de regularización de las versiones anteriores de AlkiBook. Está en curso la recopilación de los submódulos y dependencias de compilación de ONNX Runtime, y la fecha de reemplazo de 1.3.0 se añadirá cuando ocurra. Este repositorio no declara cerrado el cumplimiento jurídico de esas versiones.

Este repositorio contiene **solo código de terceros**: el código fuente correspondiente de los componentes que se distribuyeron dentro de AlkiBook, sus modificaciones, sus licencias y las instrucciones para compilarlos. No contiene código de AlkiBook.

*English summary at the end.*

## Qué versiones cubre esta página

AlkiBook para Android, **versiones 1.0.4 a 1.3.0** (versionCode 5 a 20; esta oferta se extiende también a las versiones 1.0.0 a 1.0.3, versionCode 1 a 4, sin que se hayan verificado sus binarios ni sus dependencias exactas), distribuidas por Google Play desde el 1 de septiembre de 2026 (fecha de subida de la versión 1.0.4; la primera distribución pudo ser posterior) hasta que 1.4.0 reemplace a 1.3.0 (1.3.0 sigue en distribución al 26 de diciembre de 2026; la fecha del reemplazo se añadirá cuando ocurra). Las versiones 1.0.0 a 1.0.3 (versionCode 1 a 4, agosto 2026) se distribuyeron solo en una prueba cerrada; los registros del desarrollo indican que la voz neuronal formó parte del producto desde el comienzo, por lo que, por precaución, esta oferta las incluye también.

Esas versiones incluían la biblioteca de síntesis de voz **sherpa-onnx 1.12.14**, que lleva dentro **eSpeak NG**, un programa con licencia **GNU GPL versión 3 o posterior**. Por eso, quien recibió esas versiones tiene derecho a recibir el código fuente correspondiente de esos componentes. Aquí se ofrece, para descargarlo directamente y gratis, **el código fuente que hemos reunido y verificado hasta ahora**; los elementos que siguen pendientes de recopilar o verificar se declaran expresamente en este documento y no se presentan como completos.

Si tienes una versión de AlkiBook anterior a 1.4.0 que no esté en esa lista y quieres saber qué contiene, escríbenos (ver «Contacto»).

**Desde la versión 1.4.0, AlkiBook ya no incluye eSpeak NG** ni piper-phonemize.

## Qué componentes había y con qué licencia

Las bibliotecas nativas se usaron **tal como las publica el proyecto sherpa-onnx**, sin modificaciones de AlkiBook: el archivo oficial `sherpa-onnx-1.12.14.aar` (SHA-256 `5a629a899888cb2760e245d9d5340858b15591aee7fa13644cf57199ff2829b9`), para los procesadores arm64-v8a y armeabi-v7a.

| Biblioteca dentro de la app | Qué contiene | Licencias |
|---|---|---|
| `libsherpa-onnx-jni.so` y `libsherpa-onnx-c-api.so` | sherpa-onnx, con **eSpeak NG** y piper-phonemize enlazados estáticamente, y kaldi-native-fbank, kaldi-decoder, kaldifst, OpenFst, simple-sentencepiece, cppjieba, cppinyin, hclust-cpp y kissfft | sherpa-onnx: Apache-2.0. **eSpeak NG: GPL-3.0 o posterior.** Las demás: las de cada proyecto (MIT, Apache-2.0, BSD y otras), incluidas en su código |
| `libsherpa-onnx-cxx-api.so` | sherpa-onnx | Apache-2.0 |
| `libonnxruntime.so` | ONNX Runtime 1.17.1, biblioteca aparte | MIT |
| Carpeta de datos `espeak-ng-data` (355 archivos) | Diccionarios y datos fonéticos de eSpeak NG, ya compilados | GPL-3.0 o posterior |

La app también incluía las clases Java/Kotlin del mismo AAR (Apache-2.0). Su código está en el archivo de sherpa-onnx de este paquete.

Comprobación hecha por Alkimia el 26-12-2026 sobre el paquete firmado de AlkiBook 1.3.0 (versionCode 20): contiene 355 archivos `espeak-ng-data`, con los mismos nombres que el manifiesto del paquete público de sherpa-onnx. 146 son idénticos byte a byte; 207 son idénticos salvo los finales de línea (texto con CRLF en lugar de LF, efecto de la compilación en Windows); y 2 (`cmn_dict` y `ru_dict`) son en 1.3.0 punteros de Git LFS de 132 bytes y no los diccionarios completos (no se usan para español). Su código fuente son las carpetas `dictsource/` y `phsource/` de eSpeak NG.

## Contenido del paquete

Todo el código está copiado aquí, en las versiones exactas que fija la compilación de sherpa-onnx 1.12.14. Las huellas SHA-256 son las mismas que exige esa compilación y están en `SHA256SUMS.txt`.

| Archivo | Versión exacta | Licencia |
|---|---|---|
| `fuentes/sherpa-onnx/sherpa-onnx-v1.12.14-26aa2fa9.tar.gz` | sherpa-onnx, etiqueta `v1.12.14`, commit `26aa2fa93210376a89de3a65a1a4dd320c37f5e9`, con sus scripts de compilación | Apache-2.0 |
| `fuentes/dependencias/espeak-ng-f6fed6c5….zip` | eSpeak NG, bifurcación `csukuangfj/espeak-ng`, commit `f6fed6c58b5e0998b8e68c6610125e2d07d595a7` | **GPL-3.0 o posterior** |
| `fuentes/dependencias/piper-phonemize-78a788e0….zip` | piper-phonemize, bifurcación `csukuangfj/piper-phonemize`, commit `78a788e0b719013401572d70fef372e77bff8e43` | MIT |
| `fuentes/dependencias/kaldi-native-fbank-1.22.1.tar.gz` | v1.22.1 | Apache-2.0 |
| `fuentes/dependencias/kissfft-febd4cae….zip` | commit `febd4caeed32e33ad8b2e0bb5ea77542c40f18ec` | BSD-3-Clause |
| `fuentes/dependencias/kaldi-decoder-0.2.10.tar.gz` | v0.2.10 | Apache-2.0 |
| `fuentes/dependencias/kaldifst-1.7.17.tar.gz` | v1.7.17 | Apache-2.0 |
| `fuentes/dependencias/openfst-sherpa-onnx-2024-06-19.tar.gz` | OpenFst, bifurcación `csukuangfj/openfst`, etiqueta `sherpa-onnx-2024-06-19` | Apache-2.0 |
| `fuentes/dependencias/eigen-3.4.0.tar.gz` | Eigen 3.4.0 | MPL-2.0 (principalmente; ver su `COPYING.README`) |
| `fuentes/dependencias/simple-sentencepiece-0.7.tar.gz` | v0.7 | Apache-2.0 |
| `fuentes/dependencias/cppjieba-sherpa-onnx-2024-04-19.tar.gz` | cppjieba, bifurcación `csukuangfj/cppjieba` | MIT |
| `fuentes/dependencias/cppinyin-0.10.tar.gz` | v0.10 | Apache-2.0 |
| `fuentes/dependencias/hclust-cpp-2024-09-29.tar.gz` | hclust-cpp (fastcluster), etiqueta `2024-09-29` | BSD-2-Clause |
| `fuentes/onnxruntime/onnxruntime-android-1.17.1.zip` | Paquete **ya compilado** de ONNX Runtime 1.17.1 (encabezados y bibliotecas) que la compilación de sherpa-onnx usa para enlazar. No es código fuente: es el único archivo compilado del repositorio y se incluye porque sin él no se puede compilar. Su código fuente es el de la fila siguiente | MIT |
| «Releases» de este repositorio: `onnxruntime-v1.17.1-src.tar.gz` (SHA-256 `0dfdb78d76caf87d88e50f8c9761066626f6591e19173121c448596ad89b5fb2`) | Código fuente de ONNX Runtime, etiqueta `v1.17.1`, commit `8f5c79cb63f09ef1302e85081093a3fe4da1bc7d` (231 MB; 231.228.571 bytes; generado con `git archive` del commit; árbol Git `fbfdd237d129189e7fdd2ee326a52eac2de52c8c`) | MIT |
| `modificaciones/` | Cambios de las bifurcaciones de eSpeak NG y piper-phonemize frente a sus proyectos originales: lista de commits y diferencias completas | Las del componente |
| `licencias/GPL-3.0.txt` | Texto completo de la GNU GPL versión 3 | — |

**Limitación declarada (ONNX Runtime).** El archivo de ONNX Runtime es el árbol exacto del commit `8f5c79cb63f09ef1302e85081093a3fe4da1bc7d` y **no incluye** (a) los tres submódulos de `cmake/external`: `onnx` (`https://github.com/onnx/onnx.git`, revisión `b86cc54efce19530fb953e4b21f57e6b3888534c`), `libprotobuf-mutator` (`https://github.com/google/libprotobuf-mutator.git`, `7a2ed51a6b682a83e345ff49fc4cfd7ca47550db`) y `emsdk` (`https://github.com/emscripten-core/emsdk.git`, `4e2496141eda15040c44e9bbf237a1326368e34c`); ni (b) las demás dependencias que ONNX Runtime descarga al compilarse, listadas con su origen y suma de verificación en `cmake/deps.txt` del propio archivo. Los submódulos y dependencias se obtienen de esos repositorios oficiales; **su recopilación dentro de este repositorio está en curso y todavía no está verificada**.

Esta publicación no determina el alcance de la licencia GPL sobre otras partes de AlkiBook; se limita a ofrecer el código fuente de los componentes de terceros indicados.
| `COMPILAR.md` | Cómo se compilan las bibliotecas y el AAR | — |

Las licencias exactas de cada dependencia están en el archivo de licencia que trae su propio código; la tabla las resume.

## Modificaciones

AlkiBook **no modificó** eSpeak NG ni ninguna de estas bibliotecas.

El eSpeak NG que usa sherpa-onnx es una bifurcación con cambios de sus autores (Michael Hansen y Fangjun Kuang) sobre el eSpeak NG original. Parte del commit `2f2831d9afdd6e85876feaf1be90e97bc942fe32` del proyecto original (20-05-2023) y agrega 33 commits, sobre todo para compilarlo como biblioteca en varias plataformas y para dar las funciones de fonemas que usa piper-phonemize. La lista y las diferencias completas están en `modificaciones/`. Lo mismo para piper-phonemize (17 commits sobre `fccd4f335aa68ac0b72600822f34d84363daa2bf` del original).

La compilación de sherpa-onnx también aplica dos ajustes menores a sus dependencias: tres sustituciones de texto en los archivos de compilación de OpenFst y un parche de cppinyin. Ambos están dentro del código de sherpa-onnx (`cmake/openfst.cmake` y `cmake/cppinyin.patch`).

## Cómo compilarlo

Ver `COMPILAR.md`.

## Acceso para quienes recibieron AlkiBook por Google Play

AlkiBook se distribuyó por internet, a través de Google Play. Por eso el código fuente correspondiente se ofrece de la misma forma, por internet, en este repositorio:

- **Descarga directa y gratis**, sin cuenta ni registro: botón «Code» > «Download ZIP» de GitHub, o cada archivo por separado. Todos los archivos están en este repositorio, salvo el código fuente de ONNX Runtime (231 MB; 231.228.571 bytes), que por su tamaño está adjunto a la publicación «ONNX Runtime 1.17.1 (código fuente)» en la sección «Releases» de este mismo repositorio.
- **Sin costo:** no se cobra nada por el código fuente y no hace falta comprar ni instalar nada para descargarlo.
- **Indicaciones junto a la app:** la ficha de AlkiBook en Google Play y las notas de la versión 1.4.0 dicen dónde está este repositorio. La ficha de AlkiBook en Google Play, las notas de versión y el sitio oficial indicarán dónde está este repositorio cuando se actualicen.
- **Huellas:** `SHA256SUMS.txt` permite comprobar que cada archivo es el que corresponde.

Además, quien no pueda descargarlo puede pedirlo por correo (ver «Disponibilidad y contacto»). Esa oferta complementa la descarga directa; no la reemplaza.

## Tus derechos

eSpeak NG es software libre: puedes usarlo, estudiarlo, modificarlo y redistribuirlo según la GNU GPL versión 3 o posterior (`licencias/GPL-3.0.txt`). Esos derechos los tienes directamente de sus autores, también sobre las copias que recibiste dentro de AlkiBook.

## Disponibilidad y contacto

Este repositorio se mantendrá disponible y gratis al menos hasta tres años después de la fecha en que 1.4.0 reemplace a 1.3.0 (fecha que se añadirá cuando ocurra).

Si no puedes descargarlo o necesitas otra forma de recibirlo, escribe a alkimiaproducts@gmail.com. Lo enviamos sin costo.

---

## English summary

AlkiBook for Android, **versions 1.0.4 to 1.3.0** (versionCode 5 to 20; this offer also extends to versions 1.0.0 to 1.0.3, versionCode 1 to 4, whose binaries and exact dependencies have not been verified), included the speech library **sherpa-onnx 1.12.14** (official AAR, unmodified, SHA-256 `5a629a89…29b9`), which statically links **eSpeak NG (GPL-3.0-or-later)**, and shipped the compiled `espeak-ng-data` files. This repository contains only third-party code. It provides the Corresponding Source of those components as assembled and verified so far (limitations are stated in the Spanish section above: the ONNX Runtime submodules and build-time dependencies are still being collected), for direct download free of charge and without registration (ONNX Runtime source, 231 MB, is attached to a release of this repository): sherpa-onnx at tag `v1.12.14` with its build scripts, eSpeak NG (fork `csukuangfj/espeak-ng` at `f6fed6c5`), piper-phonemize (fork at `78a788e0`), every build dependency pinned by the sherpa-onnx build, ONNX Runtime 1.17.1 (source tree only, without its submodules), the forks' changes against upstream (`modificaciones/`), build instructions (`COMPILAR.md`) and the GPL-3.0 text. AlkiBook did not modify any of these components. **Since version 1.4.0, AlkiBook no longer includes eSpeak NG.** This publication does not determine the scope of the GPL over other parts of AlkiBook. Version 1.3.0 is still being distributed as of 2026-12-26; the date of its replacement will be added when it happens. Contact: alkimiaproducts@gmail.com.
