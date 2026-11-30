# Enhancing Pothole Detection Under Challenging Lighting Conditions Using Image Processing Techniques

**Course:** ARTI 404 – Image Processing  
**University:** Imam Abdulrahman Bin Faisal University  
**Group:** 1

## Project Overview

This project investigates the effect of image enhancement techniques on pothole detection under different lighting conditions using classical image processing methods and YOLOv8n.

## Techniques Used

- Gaussian Filtering
- Canny Edge Detection
- Morphological Operations
- CLAHE
- Gamma Correction
- Illumination Correction
- Adaptive Image Enhancement
- YOLOv8n

## Project Files

| File | Description |
|---|---|
| Pothole_Detection.ipynb | Complete implementation, experiments, evaluation, and results. |
| Model_Testing.ipynb | Testing the trained model on new road images. |
| Model_Files.zip | Trained model weights and experimental settings. |
| README.txt | Detailed project instructions. |

## Dataset

Potholes Detection YOLOv8 dataset from Kaggle.

https://www.kaggle.com/datasets/anggadwisunarto/potholes-detection-yolov8

The original dataset contains 1,977 images. The final test set consists of 396 images containing 1,395 annotated potholes.

## Results

Under severe synthetic low-light conditions, gamma correction improved the F1-score from 65.58% to 67.25% and mAP@50 from 70.09% to 72.22%.

Image enhancement did not consistently improve detection performance across all lighting conditions.

## How to Run

### Main Project

1. Download Pothole_Detection.ipynb.
2. Open the notebook in Google Colab.
3. Review the saved outputs, experiments, and results.
4. To reproduce the experiments, download the dataset and follow the notebook instructions.

### Model Testing

1. Download Model_Testing.ipynb and Model_Files.zip.
2. Open Model_Testing.ipynb in Google Colab.
3. Run the first cell and upload Model_Files.zip without extracting it.
4. Run the second cell and upload a road image.
5. Compare the detection results.

No additional model training is required for testing.

## Limitations

Synthetic low-light conditions do not fully represent real nighttime photography. Further evaluation using real nighttime road images is needed.

## Tools and Libraries

Python, OpenCV, NumPy, Pandas, Matplotlib, PyTorch, Ultralytics, and Google Colab.
