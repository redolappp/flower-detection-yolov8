# Flower Detection with YOLOv8
CSC 126 Final Project, 1st Semester 2026-2027

Members: Elebeth M. Rollorata, Angel Pola G. Orajay, Jasper A. Yaun

Detects 5 flower types (daisy, dandelion, rose, sunflower, tulip) using YOLOv8s.

- Dataset: Flower Image Dataset by prathyush (Roboflow Universe, CC BY 4.0)
  https://universe.roboflow.com/prathyush/flowers-m5kiq/dataset/3
- Model: YOLOv8s, 30 epochs, image size 640, batch 16
- Test results: precision 0.759, recall 0.643, mAP50 0.716, mAP50-95 0.442
- Video: https://youtu.be/tshB_SHGiCE?si=j9dIp64iaEZoS9CT

Files:
- flower_yolov8_colab.ipynb - training and testing notebook
- flower_yolov8.py - command-line version of the code
- best.pt - trained weights

To run: open the notebook in Google Colab, add your own Roboflow API key, and run the cells in order.
