# Photo Magic – on-device models

Model files used by the Photo Magic Android app. The app downloads each file
once, the first time a feature needs it, from this repository's
[releases](https://github.com/MamunHoque/photo-magic-models/releases)
and then runs it fully on the phone (no server, no API keys).

The model files are attached to release `v1` (they are too big for git).
Every file is a redistributed copy of an openly licensed model; the original
authors and licences are listed below. Files are unchanged unless noted.

| File | Used for | Original work | Licence | Source of this conversion |
|---|---|---|---|---|
| `gfpgan_fp16.tflite` | Face restoration | GFPGAN v1.4 (Tencent ARC) | Apache-2.0 | huggingface.co/litert-community/GFPGAN-v1.4-LiteRT |
| `u2net_fp16.tflite` | Subject detection | U²-Net (Qin et al.) | Apache-2.0 | huggingface.co/litert-community/U-2-Net |
| `modnet.tflite` | Portrait matting | MODNet (Ke et al.) | Apache-2.0 | huggingface.co/litert-community/MODNet-LiteRT |
| `selfie_multiclass.tflite` | People detection | MediaPipe Selfie Multiclass (Google) | Apache-2.0 | huggingface.co/litert-community/MediaPipe-Selfie-Segmentation |
| `faceparsing.tflite` | Face parts | BiSeNet face parsing (zllrunning) | MIT | huggingface.co/litert-community/BiSeNet-Face-Parsing-LiteRT |
| `migan_fp16.tflite` | Object eraser | MI-GAN (Picsart AI Research) | MIT | huggingface.co/litert-community/MI-GAN-512-Places2-LiteRT |
| `nafnet_sidd_w32.tflite` | Denoise | NAFNet SIDD width 32 (Megvii) | MIT | huggingface.co/Binjia/nafnet-sidd-width32-litert |
| `nafnet_gopro_w32_clamped_fp16.tflite` | Deblur | NAFNet GoPro width 32 (Megvii) | MIT | converted for this app (fp16, clamped) |
| `ddcolor_tiny_fp16.tflite` | Colourise | DDColor tiny (DAMO Academy) | Apache-2.0 | huggingface.co/AtlasPilotPuppy1/ddcolor-tiny-litert |
| `dehazeformer_base.tflite` | Dehaze | DehazeFormer-MCT (Song et al.) | MIT | huggingface.co/litert-community/DehazeFormer-MCT-LiteRT |
| `places_fp16.tflite` | Scene recognition | Places365 ResNet-18 (MIT CSAIL) | MIT | huggingface.co/litert-community/Places365-ResNet18-LiteRT |
| `mobilenet_v3_large_wi8.tflite` | Object recognition | MobileNetV3-Large (Howard et al.), ImageNet | see source | huggingface.co/litert-community/MobileNet-v3-large |
| `ppocrv6_tiny_det.tflite` | Text detection | PP-OCRv6 tiny detector (PaddlePaddle) | Apache-2.0 | huggingface.co/anan19990108/pp-ocrv6-tiny-det-640-htp-onnx-tflite-qnn |
| `skysegsmall_sim-opt-fp16.param` / `.bin` | Sky detection | SkySeg (pyronear) | MIT | huggingface.co/pyronear/skyseg |
| `scratch_detect_fp16.tflite` | Scratch & crack finder | "Bringing Old Photos Back to Life" scratch detector (Microsoft) | MIT | converted for this app (see below) |

## Conversions made for this app

- **scratch_detect_fp16.tflite** – the scratch-detection UNet from
  [microsoft/Bringing-Old-Photos-Back-to-Life](https://github.com/microsoft/Bringing-Old-Photos-Back-to-Life)
  (`checkpoints_detection_FT_Epoch_latest.pt`, MIT licence, © Microsoft
  Corporation), exported with LiteRT Torch and stored with fp16 weights.
  Input `[1, 256, 256, 1]` grey in −1..1, output `[1, 256, 256, 1]`
  damage probability (sigmoid applied).
- **nafnet_gopro_w32_clamped_fp16.tflite** – NAFNet GoPro width-32 from
  [megvii-research/NAFNet](https://github.com/megvii-research/NAFNet) (MIT),
  exported to LiteRT with fp16 weights and a clamp so the output stays in range.

## Checksums (SHA-256)

See `SHA256SUMS` in this repository; the app checks every download against them.

All trademarks and model names belong to their owners. Please cite the
original papers when you use these models.
