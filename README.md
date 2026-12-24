# Plant Disease Detection and Pesticide Recommendation System

From one leaf photo, the system names the disease, outlines the diseased area, estimates how severe it is, and recommends a registered pesticide with its dose. If it is not sure, it sends the case to an expert. It runs inside a phone's web browser.

> **Status: research paper in preparation.** This repository is a project summary. The source code, notebooks and trained weights are private until the paper is published, so no files are missing. A live demo is available on request.

<!-- DEMO VIDEO: edit this file on GitHub and drag demo_video.mp4 here. Then delete this line. -->

## The problem

Spraying a whole field the same way wastes pesticide and money, and harms the environment. Small farms often have no expert nearby to say which disease a plant has, how bad it is, and what to spray.

This project is the software part of an intelligent pesticide sprinkling system. It decides **what** to spray, **how much**, and **when not to spray**. The sprinkler hardware is future work and has not been built.

## How it works

![Pipeline from leaf photo to pesticide advice or expert referral](images/pipeline.png)

1. **Name the plant.** A plant outside the 36 trained ones gets "Not known: ask an expert".
2. **Find the disease.** DenseNet121 and a Vision Transformer choose among 149 classes.
3. **Outline the lesion.** A U-Net decoder marks the diseased area.
4. **Estimate severity.** Lesion area divided by leaf area gives healthy, mild, moderate or severe.
5. **Give advice.** Product, dose, quantity for the field area and waiting period before harvest, checked against India's CIB&RC list.

## Screenshots

| Sure | Not sure | Plant not known |
|:---:|:---:|:---:|
| <img src="images/screen_sure.jpg" width="260" alt="Grape leaf: isariopsis leaf spot, 10.3% moderate severity, mancozeb 2.33 g per litre"> | <img src="images/screen_not_sure.jpg" width="260" alt="Pear leaf wrongly named as apple: not sure, no pesticide given"> | <img src="images/screen_not_known.jpg" width="260" alt="Pear leaf: not known, ask an expert"> |
| Grape leaf: disease, severity, product and dose | Pear leaf wrongly named as apple: the suggested disease is wrong, so no pesticide is given | The same pear leaf, named as another crop: sent to an expert |

## Results

The selected model is DenseNet121 + ViT-Small + U-Net. It was trained at two photo sizes: 384 x 384 pixels (most accurate) and 224 x 224 pixels (used on the phone).

| Measure | Photo size | Result |
|---|:---:|---|
| Disease accuracy (149 classes, 14,710 test images) | 384 | **94.70%** |
| Macro-F1 (every class counts equally) | 384 | 77.44% |
| Accuracy on PlantVillage (11,010 test images) | 384 | 99.04% |
| Lesion overlap with the reference outlines (Dice, PlantSeg) | 384 | 0.730 |
| Severity error on 50 expert-outlined coffee leaves | 224 | 0.58 percentage points |
| Calibration error, before and after temperature scaling | 224 | 2.17% to 0.68% |
| Pesticide advice correct, when advice is given (50.11% of images) | 224 | 98.22% |

**Field photos are harder.** Naming the plant first helps (224 x 224 model):

| Test images | Accuracy from the photo only | Accuracy with the plant named |
|---|---|---|
| All | 93.69% | 96.53% |
| PlantSeg (field photos) | 71.37% | 86.62% |
| PlantDoc (field photos) | 58.47% | 77.54% |

**Phone version** (224 x 224 model, int8):

| Measure | Result |
|---|---|
| File size | 69.1 MB, down from 132.8 MB |
| Same disease as the original model (300 images) | 99.33% |
| Time per photo on a Samsung Galaxy A35 | 0.99 s and 3.08 s in two tests |

## What was done

- Merged five image datasets into 72,556 images, 149 classes and 36 crops, with a check for duplicate images.
- Trained 19 hybrid models with and without GAN images. GAN images did not improve the results.
- Chose the final model by 10-fold cross-validation, not by its test score (macro-F1 72.50 ± 1.27%).
- Explained predictions with Grad-CAM, attention maps and SHAP.
- Built a second pipeline that classifies leaves from 38 measured features instead of photos.

## Limitations

- Accuracy is lower on field photos than on plain-background photos.
- Rare diseases are recognised less reliably, which is why macro-F1 is below accuracy.
- Only 25 of the 149 classes have a registered product in the list; 14 are healthy and 110 are sent to an expert.
- The advice has not been tested in the field. An agronomist should confirm it before use.

## Built with

Python, PyTorch, scikit-learn, XGBoost, SHAP, ONNX Runtime Web, JavaScript

## Data

Trained on PlantSeg, PlantVillage, [PlantDoc](https://github.com/pratikkayal/PlantDoc-Dataset), a sugarcane leaf dataset and a tea leaf dataset. Lara2018 (coffee) is used for severity, and [DiaMOS Plant](https://doi.org/10.5281/zenodo.5557313) (pear) only for testing.

Photos in the screenshots and video: the grape leaf is from [PlantVillage](https://arxiv.org/abs/1511.08060) (Hughes and Salathé, CC BY-SA 3.0) and the pear leaf is from DiaMOS Plant (Fenu and Malloci, CC BY 4.0). Both are shown with the model's output drawn on them.

## Author

Aadya Agarwal<br>
School of Computer Science Engineering and Information Systems, Vellore Institute of Technology, Vellore
