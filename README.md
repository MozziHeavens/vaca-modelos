# vaca-modelos 🐄🎤

Archivos del **Separador de voz** de *Lofi Vacas Espaciales* (MozziHeavens). La app no los trae adentro para no pesar
de más: la primera vez que se usa el Separador baja de aquí el motor (solo el de tu teléfono) y el modelo que le toca,
y comprueba su huella (`SHA256SUMS`) antes de usarlos. Desde el Separador se pueden borrar.
Este repositorio también sirve de copia de respaldo por si los originales dejan de estar disponibles.

## Qué hay

| Archivo | Qué es | Peso |
|---|---|---|
| `modelos/voc_ft_fp16.onnx` | UVR-MDX-NET-Voc_FT, convertido a media precisión (fp16) | 33 MB |
| `modelos/uvr_9482_fp16.onnx` | UVR_MDXNET_9482, convertido a fp16 (para teléfonos con poca RAM) | 15 MB |
| `motor/arm64-v8a.zip` | Motor ONNX Runtime 1.27.0 para teléfonos de 64 bits (`libonnxruntime.so` + `libonnxruntime4j_jni.so`) | 10 MB |
| `motor/armeabi-v7a.zip` | El mismo motor para teléfonos de 32 bits | 9 MB |
| `motor/onnxruntime-android-1.27.0-arm.aar` | El AAR original (sin x86), de respaldo; de acá salen los dos zip | 20 MB |

## Créditos

- **Ultimate Vocal Remover (UVR)** — Anjok07 y colaboradores. Modelo *UVR-MDX-NET-Voc_FT* entrenado por
  Kimberley Jensen; *UVR_MDXNET_9482* de Anjok07. Origen: <https://github.com/TRvlvr/model_repo>
  (release `all_public_uvr_models`). Proyecto: <https://github.com/Anjok07/ultimatevocalremovergui>
- **MDX-Net** — arquitectura de Kuielab (Music Demixing Challenge 2021): <https://github.com/kuielab/mdx-net>
- **ONNX Runtime** — Microsoft Corporation: <https://github.com/microsoft/onnxruntime>
  (Maven Central `com.microsoft.onnxruntime:onnxruntime-android:1.27.0`; aquí sin las librerías x86).

### Cambios hechos aquí
Los dos modelos se pasaron de fp32 a fp16 con `onnxconverter-common` (entradas y salidas en float). Diferencia medida
contra el original: −69 dB (no se oye).

En el motor, a `libonnxruntime4j_jni.so` se le agregó su nombre interno (DT_SONAME) con `patchelf --set-soname
libonnxruntime4j_jni.so`: el original no lo trae, y sin él Android no puede reconocerla cuando la app la carga desde su
carpeta. El código no cambia. Nada más fue modificado.

Parámetros para usarlos (de `model_data` de UVR):
- Voc_FT: n_fft 7680, hop 1024, dim_f 3072, dim_t 256, compensación 1.021
- 9482: n_fft 6144, hop 1024, dim_f 2048, dim_t 256, compensación 1.035

## Licencias
Todo lo que hay aquí se distribuye bajo licencia **MIT** por sus autores. Los avisos completos están en
[`LICENCIAS.md`](LICENCIAS.md). Este repositorio no cambia esas licencias.
