<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="Electronics Component YOLO: names Arduino parts from a live camera. 83.8% mAP at 0.5.">
</p>

<h1 align="center">Electronics Component YOLO</h1>

<p align="center">
  <strong>A camera model that names the electronics on your desk.</strong><br>
  It knows six parts, and it is the first vision model I trained myself.
</p>

<p align="center">
  <a href="https://www.youtube.com/shorts/uX19OdouWhk"><img src="https://img.shields.io/badge/Watch_the_Short-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the Short"></a>
  <a href="https://www.youtube.com/shorts/v1GlROchoTc"><img src="https://img.shields.io/badge/Why_it_counted_7_parts-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Why it counted 7 parts"></a>
  <a href="https://www.youtube.com/shorts/G9eG3yroYsg"><img src="https://img.shields.io/badge/How_I_fixed_it-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="How I fixed it"></a>
</p>

Every electronics lab has a box of small boards that all look the same. This YOLO model tells six of them apart, in a photo, a video or a live camera.

<p align="center">
  <a href="https://www.youtube.com/shorts/uX19OdouWhk"><img src="docs/images/watch.webp" width="100%" alt="Play the YouTube Short: Can YOLO Identify All 6 Electronics Parts on My Desk?"></a>
</p>

## What it sees

<p align="center">
  <img src="docs/images/predictions.webp" width="82%" alt="Sixteen test photos of boards on cloth, tables and hands, each part boxed and named with a confidence score">
</p>

<p align="center">
  <sub>Test photos, with the model's own boxes.</sub>
</p>

## How good is it?

It scores **83.8%** on mAP at 0.5, the usual test for this kind of model. It covers both finding a part and naming it right.

| Part | Score |
|---|---:|
| Arduino Uno | 99.5% |
| DHT11 temperature sensor | 89.9% |
| Soil moisture sensor | 87.2% |
| 16x2 LCD with I2C | 82.8% |
| ESP32 | 75.3% |
| HC-SR04 distance sensor | 68.2% |

<p align="center">
  <img src="docs/images/precision-recall.webp" width="78%" alt="Precision and recall curves for the six parts, 0.838 mAP at 0.5 overall">
</p>

The Arduino is big, blue and easy. The HC-SR04 is the hardest of the six.

## Good to know

- **It knows only these six parts.** Show it something else and it may still pick the closest one. In one of the photos above, it calls a wristwatch a DHT11.
- **New conditions are harder.** Other lighting and other brands of board can lower the score.

## What is here

- [`my_model.pt`](my_model.pt): the trained model.
- [`yolo_detect.py`](yolo_detect.py): runs it on a photo, a video or a camera.
- [`results.csv`](results.csv): every number from the 60 training epochs.
- [`NOTES.md`](NOTES.md): my notes on how YOLO training works, from simple to advanced.

Thanks to [EdjeElectronics](https://colab.research.google.com/github/EdjeElectronics/Train-and-Deploy-YOLO-Models/blob/main/Train_YOLO_Models.ipynb) for the guide I learned this from.

This project is finished and archived. Thank you for stopping by.

## Licence

© 2026 Sanskar Tiwari. All rights reserved. You may view this project, but you need my written permission to use any part of it. See [LICENSE](LICENSE).

The model and script are built with Ultralytics YOLO, whose AGPL-3.0 terms still apply.

<p align="center"><sub><b>Electronics Component YOLO</b> · <a href="https://santiwari07.github.io">More projects by Sanskar Tiwari</a></sub></p>
