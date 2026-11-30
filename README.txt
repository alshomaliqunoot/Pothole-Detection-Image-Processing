ARTI 404 - Image Processing | Group 1
Enhancing Pothole Detection Under Challenging Lighting Conditions Using Image Processing Techniques

FILES
Pothole_Detection.ipynb - full implementation, with saved experimental outputs.
Model_Testing.ipynb - independent model setup and testing on uploaded road images.
Model_Files.zip - trained weights and settings (supplied separately by the group).

VIEW RESULTS
Open Pothole_Detection.ipynb in Colab or Jupyter. The saved outputs are available without training. Some saved output labels retain the wording used during the original run.

TEST THE SAVED MODEL
1. Open Model_Testing.ipynb in Google Colab. CPU is sufficient; GPU is optional.
2. Run the first code cell. Upload Model_Files.zip when requested.
3. Run the second code cell and select road images. Repeat this cell for more images.
Use only the weights package supplied by the project group. Its SHA-256 checksum is checked against the saved settings. Internet access is needed for library installation if required. Colab free-tier usage limits apply.

Model_Files.zip must contain these three files at its root:
  best.pt
  final_experiment_settings.json
  environment_info.json

REPRODUCE THE RESEARCH
Dataset: Potholes-Detection-YOLOv8
https://www.kaggle.com/datasets/anggadwisunarto/potholes-detection-yolov8
Access date recorded in proposal: September 18, 2026.
Download the dataset archive and name it archive.zip. Use a fresh GPU Colab runtime and follow Sections 1-10 of Pothole_Detection.ipynb in order. The research workflow writes results to MyDrive/Pothole_Project in the user's own Google Drive. The full run requires dataset access, storage and GPU time; numerical reproducibility across environments is not guaranteed. The standalone model testing workflow does not require the dataset or Google Drive.

The project evaluates synthetic reduced brightness as well as brightness/contrast subgroups of original images. It is an academic experiment, not a validated road-safety system.
