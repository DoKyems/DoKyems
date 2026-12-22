# Do-Gyeom Kim

**Medical image analysis · Computer vision**　/　Hansung University, Seoul

I study how to train compact vision models with limited data and how small changes to an image affect their predictions.

## Research

### [PMSLK-Net](https://github.com/DoKyems/PMSLK-Net) · Brain tumor classification from MRI

*First author · Supervised by Prof. Sung Hoon Jung · Manuscript prepared for submission*

I co-designed and implemented a multi-scale CNN and proposed pruning each branch separately. I chose the baselines and evaluation metrics, co-designed the ablation studies, ran the experiments and co-wrote the manuscript with Prof. Jung.

[Model and training](https://github.com/DoKyems/PMSLK-Net)　·　[Experiments](https://github.com/DoKyems/PMSLK-Net#experiments)　·　[Reproduction guide](https://github.com/DoKyems/PMSLK-Net#reproduce-a-result)

## Selected projects

| Project | What I built | Explore |
| :--- | :--- | :--- |
| [Blood cell classification](https://github.com/DoKyems/BloodCell-DINOv2) | A DINOv2 classifier evaluated under FGSM perturbations | [Results](https://github.com/DoKyems/BloodCell-DINOv2#two-ways-to-test-the-same-checkpoints) · [Code](https://github.com/DoKyems/BloodCell-DINOv2/tree/main/src) |
| [MOViT](https://github.com/DoKyems/MOViT) | 3D sports motion analysis with synchronized video and joint angles | [Web](https://movit3d.com/) · [iOS](https://apps.apple.com/kr/app/movit/id6842790304) |
| [JanusNet](https://github.com/DoKyems/JanusNet) | A hybrid attack on aerial object detection | [Results](https://github.com/DoKyems/JanusNet#validation-results) · [Demo](https://github.com/DoKyems/JanusNet#run-the-demo) |
| [ForensiFace](#forensiface) | Frame-level deepfake detection and visual explanations | [Inference pipeline](#forensiface) |
| [Jinsimwoo](https://github.com/DoKyems/Jinsimwoo) | A staff app, timekeeping tool and digital menu used at the restaurant | [Screens](https://github.com/DoKyems/Jinsimwoo) · [Code](https://github.com/DoKyems/Jinsimwoo/tree/main/apps) |

### Blood cell classification

*Individual course project · Sep – Dec 2025*

I trained an eight-class blood cell classifier with a frozen DINOv2 backbone, then fine-tuned the last two blocks, final normalization and head with clean and FGSM examples. I compared the original evaluation with a replay of 10,240 saved images. At the three smallest perturbation strengths, corresponding PNG files were byte-for-byte identical.

[Experiment and results](https://github.com/DoKyems/BloodCell-DINOv2) · [Training code](https://github.com/DoKyems/BloodCell-DINOv2/blob/main/src/train.py) · [Pixel audit](https://github.com/DoKyems/BloodCell-DINOv2/blob/main/src/audit_inputs.py)

### MOViT

*Independent project · Sep 2026 – Present · [Web](https://movit3d.com/) · [App Store](https://apps.apple.com/kr/app/movit/id6842790304)*

I built and released an iOS and web app that lets athletes scrub through a recording and inspect their 3D pose at any frame. I integrated person detection, tracking and 3D pose estimation, then calculated joint angles from smoothed poses and synchronized the plots with playback.

[Project and iOS build](https://github.com/DoKyems/MOViT) · [Frame-by-frame example](https://github.com/DoKyems/MOViT#follow-one-frame-through-the-app)

### [JanusNet](https://github.com/DoKyems/JanusNet)

*Team capstone · Mar – Jun 2026 · Top Excellence Award*

I proposed and implemented a hybrid attack that causes YOLO to miss real objects and report false detections. I compared each attack with the combined method and a clean baseline on VisDrone, measuring both detection accuracy and image similarity.

[Validation table](https://github.com/DoKyems/JanusNet#validation-results)　·　[Training](https://github.com/DoKyems/JanusNet/tree/main/training)　·　[Video renderer](https://github.com/DoKyems/JanusNet/tree/main/demo)

### ForensiFace

*Team capstone · Mar – Jun 2026 · Outstanding Project Award*

I built the AI pipeline for reviewing suspected deepfake videos. My work covered face preprocessing, inference with an existing checkpoint and visual explanations.

| Stage | What I implemented |
| :--- | :--- |
| Prepare frames | Locate faces with RetinaFace and crop each face for the classifier. |
| Score a face | Run EfficientNet-B4 on the crop to obtain a frame-level prediction. |
| Inspect the decision | Display the score alongside a LayerCAM heatmap so a reviewer can see which regions of the face contributed to that score. |

The heatmap explains a model prediction. It cannot establish which pixels were edited or authenticate an entire video.

## Client work

### [Jinsimwoo · Restaurant Operations Suite](https://github.com/DoKyems/Jinsimwoo)

*Paid client project · Jun 2026 – Present · In use at the restaurant*

The owner commissioned me to build tools for reservations, table assignments, shift scheduling and menu updates. I also built a timekeeping tool that reconciles app and spreadsheet records when shifts end after midnight.

[Staff app](https://github.com/DoKyems/Jinsimwoo/tree/main/apps/operations)　·　[Attendance](https://github.com/DoKyems/Jinsimwoo/tree/main/apps/operations/app/office)　·　[Digital menu](https://github.com/DoKyems/Jinsimwoo/tree/main/apps/menu)
