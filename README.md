# Orión / Iris

Asistente de voz para Android, en español rioplatense. Se llama Orión o Iris, a elección.

**Es una versión de prueba: puede fallar.** No es inteligencia artificial de charla: hace una lista de cosas concretas (plata y deudas, hábitos, agenda y cumpleaños, alarmas y temporizadores, listas, recetas, cuentas, memoria y búsquedas). La voz y el oído funcionan en el teléfono.

## Qué teléfono hace falta

- Android 12 o más nuevo, con procesador de 64 bits (arm64).
- Unos 2 GB libres.
- Se probó en un solo modelo, un Redmi Note 13 Pro.

## Cómo instalar

1. En el teléfono, abrí la [última versión](https://github.com/alexn388/orion-asistente/releases/latest) y bajá `asistente-publica-completa.apk`. Es grande: conviene con wifi. (El archivo `liviana` es para las actualizaciones: en un teléfono nuevo no alcanza.)
2. Tocá el archivo bajado. Android pide permiso para instalar apps de ese origen: aceptalo.
3. Si Google Play Protect avisa que no conoce la app, es porque no está en Google Play. Instalala solo si la bajaste de esta página.
4. Abrila. Elegís Orión o Iris y una guía hablada sigue sola: pide los permisos y te enseña a hablarle. Lleva unos 15 minutos.

Después se le habla diciendo «Che Orión» o «Che Iris».

## Versiones nuevas

La app pregunta en esta página una vez por día si hay una versión nueva, y avisa. Se baja solo si la confirmás («Che Orión, instalá la actualización» y «confirmo»), y Android pide un toque para instalarla. Tus datos quedan.

## Qué guarda

- En el teléfono, en el espacio de la app: lo que anotás, los ajustes y las recetas guardadas. No hay cuenta ni servidor propio.
- Un registro técnico con lo que oye y entiende, en la carpeta de la app. Puede incluir frases dichas cerca del teléfono, aunque no le hables. No se manda solo: sale si lo sumás al informe de fallas, o si alguien conecta el teléfono a una computadora. «Borrar todo» no lo borra; se va al desinstalar.
- Un registro aparte para el informe de fallas, que dura catorce días.
- Las copias de tus datos, en la carpeta que elijas, con contraseña si la ponés. No se borran al desinstalar ni con «Borrar todo». Si esa carpeta se sube a una nube, las copias van con ella.

## Qué sale a internet

- Las búsquedas (a Wikipedia en español) y las recetas (a cocinerosargentinos.com, kulinariarecetas.com.ar, elgourmet.com y cuk-it.com), cuando las pedís.
- La consulta de versiones nuevas y su bajada, a GitHub. No manda ningún dato tuyo; se apaga en Ajustes, Actualizaciones.
- El informe de fallas no sale solo: lo ves antes y lo mandás vos, por donde quieras.

Los sitios que se consultan ven la dirección de internet del teléfono, como con cualquier navegador. El detalle completo está en la app, en Acerca de.

## Derechos

Orión / Iris es de código cerrado. © 2026 alexn388. Todos los derechos reservados. Acá se publica solo la app para instalar.

## Créditos de terceros

Cada uno conserva sus derechos y su licencia. Las licencias completas están en la app, en Acerca de.

- Voz: Sharvard medium, de [Piper](https://github.com/rhasspy/piper) (MIT), adaptada para la app. Corpus Sharvard, de Aubanel, García Lecumberri y Cooke, 2014, CC BY 3.0, doi 10.7488/ds/75. Base de la voz: [Hi-Fi TTS](https://openslr.org/109), CC BY 4.0.
- Reconocimiento de pedidos: [Canary 180M Flash](https://huggingface.co/nvidia/canary-180m-flash), © NVIDIA, CC BY 4.0, convertido a int8.
- Activación: [Vosk](https://alphacephei.com/vosk) y su modelo chico en español, Apache 2.0.
- Motor de voz: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), Apache 2.0.
- Clasificador: [multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small), MIT.
- [ONNX Runtime](https://github.com/microsoft/onnxruntime), de Microsoft, MIT.
- Detección de voz: [android-vad](https://github.com/gkonovalov/android-vad), MIT, con el detector de WebRTC, BSD.
- [JNA](https://github.com/java-native-access/jna), Apache 2.0, con libffi, MIT.
- Android Jetpack y Kotlin, Guava, JSpecify y JetBrains annotations, Apache 2.0.
- Dentro de esas bibliotecas van además Kaldi, OpenFst, OpenBLAS, LAPACK, CLAPACK, Eigen ([código](https://gitlab.com/libeigen/eigen)), KISS FFT y otras, detalladas en Acerca de.
- Wikipedia: CC BY-SA 4.0. Las recetas son de cada sitio.
