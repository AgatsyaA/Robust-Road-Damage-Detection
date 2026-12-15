# Robust Road Damage Detection Using Deep Learning

### A YOLO-Based Approach to Smart Infrastructure Monitoring

**Author:** Agatsya Acharya  
**University:** Rice University  
**Course:** ELEC/COMP 576 – Deep Learning  
**Project Type:** Individual Research Project  
**Year:** 2026  

## 1. Project Overview

Road infrastructure deteriorates over time due to environmental conditions, traffic loads, and material degradation. Traditional road inspection methods rely heavily on manual surveys, which can be time-consuming, expensive, and difficult to scale.

This project investigates the application of deep learning to automated road damage detection using YOLOv8n. Beyond conventional object detection, the study evaluates the reliability of the trained model under degraded imaging conditions that may occur during real-world road inspections.

## 2. Research Question

How robust is a lightweight YOLO-based road damage detection model when exposed to changes in image brightness, Gaussian blur, and Gaussian noise?

The objective is to understand how image quality influences detection accuracy, localization performance, and model reliability in practical infrastructure monitoring applications.

## 3. Existing Approaches and Research Gap

Existing road damage detection solutions can broadly be categorized into traditional image processing, convolutional neural network-based approaches, and modern object detection architectures.

| Existing Approach | Primary Focus | Remaining Challenge |
| --- | --- | --- |
| Traditional image processing | Edge detection, thresholding, and feature extraction | Sensitivity to lighting, shadows, and road textures |
| CNN-based approaches | Automated feature extraction and damage classification | Localization and computational efficiency depend on architecture |
| RDD-YOLO | Improving road damage detection performance through architectural modifications | Robustness under controlled image degradation remains a separate evaluation question |
| YOLOv8-PD | Improving road damage detection using an enhanced YOLOv8 architecture | Detection accuracy alone does not establish reliability under degraded imaging conditions |
| Proposed study | Controlled robustness evaluation using YOLOv8n | Identifies performance degradation, class-specific weaknesses, and failure patterns |

### Research Contribution

Rather than introducing another modified YOLO architecture, this project investigates the reliability of an existing lightweight object detection model under controlled imaging disturbances.

The same trained model, test images, and ground-truth annotations are used across all experimental conditions, enabling a consistent comparison of performance.

The contribution of this research includes:

- Controlled evaluation under four imaging conditions.
- Quantification of detection performance degradation.
- Class-specific robustness analysis.
- False-positive and false-negative analysis.
- Investigation of inference efficiency.
- Identification of challenges associated with practical deployment.

Comparisons with published research are conceptual rather than direct numerical benchmarks because datasets, training configurations, and evaluation protocols may differ.

## 4. Dataset

The project utilizes the Road Damage Dataset 2022 (RDD2022), focusing on images collected in the United States and the Czech Republic.

### Dataset Distribution

| Dataset Split | Number of Images |
| --- | --- |
| Training | 5,340 |
| Validation | 1,144 |
| Testing | 1,145 |
| Total | 7,629 |

### Damage Categories

| Class | Description |
| --- | --- |
| D00 | Longitudinal cracks |
| D10 | Transverse cracks |
| D20 | Alligator cracks |
| D40 | Potholes |

Dataset preprocessing includes duplicate filtering, annotation conversion from XML to YOLO format, bounding-box validation, and reproducible dataset splitting.

## 5. Model Architecture and Training

The project uses a pretrained YOLOv8n object detection model with transfer learning.

| Parameter | Configuration |
| --- | --- |
| Model | YOLOv8n |
| Input resolution | 640 × 640 |
| Epochs | 20 |
| Batch size | 16 |
| Random seed | 42 |
| Hardware | NVIDIA Tesla T4 GPU |
| Model parameters | Approximately 3.13 million |
| Computational complexity | 8.6 GFLOPs |
| Training time | Approximately 26 minutes |

YOLOv8n was selected because of its lightweight architecture and potential suitability for computationally constrained infrastructure monitoring applications.

## 6. Experimental Methodology

Four experimental conditions were evaluated using the same trained model and held-out test dataset.

| Experiment | Description |
| --- | --- |
| Clean baseline | Original test images |
| Reduced brightness | Pixel intensities multiplied by 0.5 |
| Gaussian blur | 9 × 9 Gaussian kernel with sigma = 2 |
| Gaussian noise | Zero-mean Gaussian noise with standard deviation = 25 |

All four conditions preserve the original ground-truth annotations.

### Evaluation Metrics

- Precision
- Recall
- Mean class F1-score
- mAP@50
- mAP@50–95
- Class-specific average precision
- False positives and false negatives
- Model inference time

## 7. Experimental Results

| Condition | Precision | Recall | F1-score | mAP@50 | mAP@50–95 |
| --- | --- | --- | --- | --- | --- |
| Clean | 42.33% | 45.90% | 42.04% | 41.82% | 21.74% |
| Reduced brightness | 50.79% | 42.97% | 42.43% | 41.81% | 21.77% |
| Gaussian blur | 23.98% | 21.97% | 22.45% | 17.79% | 7.16% |
| Gaussian noise | 36.62% | 24.58% | 25.56% | 19.80% | 8.71% |

### Robustness Comparison

| Condition | Relative Reduction in mAP@50 |
| --- | --- |
| Clean baseline | 0% |
| Reduced brightness | 0.04% |
| Gaussian blur | 57.46% |
| Gaussian noise | 52.65% |

The results demonstrate that different imaging disturbances affect road damage detection performance differently.

The model maintained approximately the same mAP@50 under the tested brightness reduction. However, Gaussian blur and Gaussian noise resulted in substantial performance degradation.

## 8. Class-Specific Performance

The following table presents average precision at an IoU threshold of 0.50.

| Damage Class | Clean | Reduced Brightness | Blur | Noise |
| --- | --- | --- | --- | --- |
| Longitudinal cracks | 64.26% | 64.21% | 30.47% | 32.25% |
| Transverse cracks | 52.42% | 52.68% | 24.26% | 22.34% |
| Alligator cracks | 44.27% | 44.93% | 14.33% | 21.69% |
| Potholes | 6.35% | 5.41% | 2.11% | 2.93% |

Longitudinal cracks achieved the highest average precision across the tested conditions, while pothole detection remained particularly challenging.

The results highlight the importance of evaluating individual damage categories rather than relying exclusively on aggregate performance metrics.

## 9. Key Findings

- The model demonstrated relative stability under the tested brightness reduction.
- Gaussian blur produced the largest reduction in overall detection performance.
- Gaussian noise substantially reduced detection reliability.
- Pothole detection remained challenging across all experimental conditions.
- Model inference time remained approximately 4.3–4.5 milliseconds per image on the tested GPU, excluding preprocessing and postprocessing.
- Computational efficiency does not necessarily guarantee robustness under degraded imaging conditions.

## 10. Limitations

- The dataset was restricted to two countries from RDD2022.
- Damage categories were unevenly represented.
- Only one severity level was evaluated for each imaging disturbance.
- The model was not evaluated in a live road inspection environment.
- The experiments were conducted using a single trained model rather than multiple independent training runs.
- Synthetic image degradation may not fully represent complex real-world environmental conditions.

## 11. Future Work

Potential research extensions include:

- Training with corruption-aware data augmentation.
- Evaluating larger YOLO architectures.
- Improving minority-class representation.
- Testing multiple levels of image degradation.
- Investigating image restoration and enhancement techniques.
- Evaluating cross-country generalization.
- Conducting real-world road inspection experiments.
- Exploring deployment on edge computing devices.

## 12. Repository Contents

The Jupyter notebook included in this repository contains:

- Dataset acquisition and preprocessing
- Exploratory data analysis
- Dataset visualization
- YOLOv8n model training
- Model visualization
- Image degradation experiments
- Performance evaluation
- Confusion matrix analysis
- Class-specific evaluation
- False-positive and false-negative analysis
- Experimental graphs and visualizations

## 13. Reproducing the Experiments

### Requirements

- Python
- Jupyter Notebook or Google Colab
- PyTorch
- Ultralytics
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Pillow
- ImageHash
- PyYAML

### Execution

1. Download or clone this repository.
2. Open the provided Jupyter notebook in Google Colab or Jupyter Notebook.
3. Enable GPU acceleration where available.
4. Install the dependencies specified in the notebook.
5. Execute the dataset acquisition and preprocessing cells.
6. Train the YOLOv8n model.
7. Generate the degraded test datasets.
8. Execute the evaluation and visualization cells.

The notebook includes saved experimental outputs for reviewing the results without repeating the entire training process.

Minor numerical differences may occur depending on hardware, software versions, and execution environments.

## 14. References and Resources

1. Arya et al., RDD2022: A Multi-national Image Dataset for Automatic Road Damage Detection. [https://doi.org/10.1002/gdj3.260](https://doi.org/10.1002/gdj3.260)
2. RDD-YOLO: Road Damage Detection Based on an Improved YOLO Algorithm. [https://doi.org/10.3390/app14083360](https://doi.org/10.3390/app14083360)
3. Michaelis et al., Benchmarking Robustness in Object Detection: Autonomous Driving when Winter is Coming. [https://arxiv.org/abs/1907.07484](https://arxiv.org/abs/1907.07484)
4. Ultralytics YOLOv8 Documentation. [https://docs.ultralytics.com/models/yolov8/](https://docs.ultralytics.com/models/yolov8/)
5. RDD2022 Dataset Repository. [https://github.com/sekilab/RoadDamageDetector](https://github.com/sekilab/RoadDamageDetector)

## 15. Author Contributions

This project was independently completed by Agatsya Acharya, including literature review, research design, dataset preparation, model selection, implementation, training, experimental evaluation, error analysis, visualization, and technical documentation.

## Acknowledgments

This research was conducted as part of the ELEC/COMP 576 Deep Learning course at Rice University.
