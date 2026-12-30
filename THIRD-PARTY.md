# Third-party components

AQRIO is built with the components below. Their license texts are installed with the program, in the `licenses` folder.

- PySide6_Essentials 6.12.1: LGPL v3, https://www.gnu.org/licenses/lgpl-3.0.txt; source: https://code.qt.io
- shiboken6 6.12.1: LGPL v3, same as PySide6
- numpy 2.5.5: BSD 3-Clause
- opencv-python-headless 5.1.0.95: Apache 2.0
- onnxruntime-directml 1.24.4: MIT, https://github.com/microsoft/onnxruntime
- ctranslate2 4.9.5: MIT, https://github.com/OpenNMT/CTranslate2
- sentencepiece 0.2.3: Apache 2.0, https://github.com/google/sentencepiece
- dxcam 0.3.0: MIT
- comtypes 1.5.1: MIT
- nvidia-cublas-cu12 12.9.2.10: NVIDIA CUDA Toolkit EULA
- pyinstaller 6.22.3: GPL v2 with an exception for compiled programs

Python 3.12: PSF License, https://docs.python.org/3.12/license.html
The Qt libraries are separate files, in _internal/PySide6, and can be replaced with other compatible versions.

## Included models

- PP-OCRv5 and PP-OCRv6 (text detection and recognition, PaddleOCR), Apache License 2.0, https://github.com/PaddlePaddle/PaddleOCR
- opus-mt-tc-big-en-ro (Helsinki-NLP), converted to 8 bits, CC BY 4.0, https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-ro
- quickmt-en-ro, CC BY 4.0, https://huggingface.co/quickmt/quickmt-en-ro

## Language packs, downloaded only when you ask for them

- https://huggingface.co/monkt/paddleocr-onnx, Apache 2.0
- https://huggingface.co/quickmt/quickmt-ar-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-bn-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-cs-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-da-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-de-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-el-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-ar, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-bn, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-cs, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-da, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-de, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-el, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-es, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-fa, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-fr, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-he, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-hi, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-hu, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-id, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-is, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-it, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-ja, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-ko, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-lv, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-pl, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-pt, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-ru, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-sv, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-th, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-tr, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-uk, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-ur, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-vi, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-en-zh, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-es-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-fa-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-fr-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-he-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-hi-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-hu-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-id-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-is-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-it-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-ja-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-ko-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-lv-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-pl-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-pt-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-ro-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-ru-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-sv-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-th-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-tr-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-uk-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-ur-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-vi-en, CC BY 4.0
- https://huggingface.co/quickmt/quickmt-zh-en, CC BY 4.0
