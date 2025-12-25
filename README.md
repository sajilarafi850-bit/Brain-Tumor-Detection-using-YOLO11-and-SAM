Brain Tumor Detection using YOLOv11 and SAM
This project implements a state-of-the-art medical imaging pipeline for detecting and segmenting brain tumors from MRI scans. It leverages YOLOv11 for high-accuracy object detection and the Segment Anything Model (SAM) for precise tumor boundary segmentation.

Key Features:
Object Detection: Uses YOLOv11 to identify and localize brain tumors with high confidence.

Automated Segmentation: Integrates SAM (Segment Anything Model) to generate masks for the detected tumors, assisting in volumetric analysis.

Multi-Class Support: Capable of detecting multiple types of tumors (as defined in the dataset's data.yaml).

Cloud Optimized: Designed to run seamlessly on Google Colab with GPU acceleration.

Tech Stack:
Framework: Ultralytics

Models: YOLOv11 (Detection), SAM (Segmentation)

Languages: Python

Libraries: OpenCV, PyTorch, Matplotlib

📋 Project Workflow
Environment Setup: Installation of the ultralytics package and mounting Google Drive for dataset access.

Training: Fine-tuning the YOLOv11 model on a custom brain tumor dataset for 10 epochs.

Inference: Running the trained model on test MRI images to produce bounding boxes.

Refinement: Passing the detection boxes into the SAM model to generate pixel-perfect segmentations.

Results
The model was trained on a dataset containing over 1,300 images. During training, the pipeline utilized:

Image Size: 640x640

Optimizer: AdamW

Hardware: NVIDIA Tesla T4 GPU

 How to Use
Clone this repository.

Install requirements: pip install ultralytics.

Open the .ipynb notebook in Google Colab.

Update the dataset_path to point to your MRI data.

Run all cells to train and visualize results.

