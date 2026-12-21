# Do-Gyeom Kim

I study medical image analysis and computer vision at Hansung University. My research focuses on training compact models with limited data and evaluating how vision models respond to changes in their inputs.

## Research

### [PMSLK-Net](https://github.com/DoKyems/PMSLK-Net) · Brain tumor classification from MRI

I co-designed and implemented a multi-scale CNN and proposed pruning its branches separately. I selected the baseline models and evaluation metrics, co-designed the ablation studies, and ran the experiments. I co-wrote the manuscript as first author with Prof. Sung Hoon Jung.

[Model and training code](https://github.com/DoKyems/PMSLK-Net) · [Experiments](https://github.com/DoKyems/PMSLK-Net#experiments) · [Reproduction guide](https://github.com/DoKyems/PMSLK-Net#reproduce-a-result)

## Computer vision projects

### Blood cell classification

*Individual course project · Sep–Dec 2025*

How does the strength of an image perturbation affect a blood cell classifier? I fine-tuned selected layers of DINOv2 and trained the classifier with adversarial examples. I evaluated the model at several perturbation levels using the fast gradient sign method (FGSM).

### MOViT

*Independent project · 3D sports motion analysis*

I built and released MOViT for iOS and the web. An athlete can move through a recording and see the corresponding 3D pose and joint angles at the same instant.

- Integrated person detection and tracking with 3D pose estimation.
- Computed joint angles from smoothed pose sequences and synchronized the plots with video and 3D playback.

[Web app](https://movit3d.com/) · [App Store](https://apps.apple.com/kr/app/movit/id6842790304)

### [JanusNet](https://github.com/DoKyems/janusnet-portfolio)

*Team capstone · Mar–Jun 2026 · Object detection on drone footage*

I proposed and implemented a hybrid attack that combines missed detections with false detections. I designed and ran experiments comparing YOLO on clean VisDrone images, each attack separately, and the combined attack. I analyzed detection performance alongside image similarity.

[Results](https://github.com/DoKyems/janusnet-portfolio#validation-results) · [Video demo instructions](https://github.com/DoKyems/janusnet-portfolio#run-the-demo) · [Code](https://github.com/DoKyems/janusnet-portfolio)

### ForensiFace

*Team capstone · Mar–Jun 2026 · Video deepfake detection*

I implemented the inference and visualization pipeline for a web application. The pipeline detects faces with RetinaFace, preprocesses each crop, and runs EfficientNet-B4 on individual frames. I used LayerCAM to show which facial regions contributed to each prediction alongside the frame scores.

## Software

### [Jinsimwoo · 진심우](https://github.com/DoKyems/jinsimwoo-portfolio)

I built a staff app, a digital menu, and an attendance reconciliation tool for a restaurant. The staff app connects reservations with table assignments and shift schedules. The attendance tool matches clock-in and clock-out records from the app and spreadsheets, including shifts that end after midnight.

[Staff app](https://github.com/DoKyems/jinsimwoo-portfolio/tree/main/apps/operations) · [Digital menu](https://github.com/DoKyems/jinsimwoo-portfolio/tree/main/apps/menu) · [Attendance](https://github.com/DoKyems/jinsimwoo-portfolio/tree/main/apps/operations/app/office) · [Screenshots and setup](https://github.com/DoKyems/jinsimwoo-portfolio)
