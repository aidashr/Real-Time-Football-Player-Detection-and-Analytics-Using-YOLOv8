# Real-Time Football Player Detection and Analytics Using YOLOv8

This project implements a football player **object detection** pipeline using **YOLOv8** (Ultralytics). It covers dataset loading, model training, validation, and running inference on images/video frames for sports analytics use cases.

---

## Project Highlights

- Trained a YOLOv8 detector on a curated **Roboflow dataset (127 images, 3,528 annotations)**.
- Achieved **mAP@50 = 0.922** and **mAP@50–95 = 0.533** on the validation set.
- Produced visual inference outputs with predicted bounding boxes for football players.

---

## Tech Stack

- **Python**
- **Ultralytics YOLOv8**
- **Roboflow dataset format**
- **Jupyter Notebook**

---

## Repository Contents

- `football_player_detection.ipynb` — end-to-end notebook (setup → training → validation → inference)

---

## How It Works

1. **Dataset Preparation**
   - Uses a Roboflow-exported dataset in YOLO format.
   - Includes labeled bounding boxes for player detection.

2. **Model Training**
   - Trains a YOLOv8 model with standard YOLO augmentation/training routines.

3. **Evaluation**
   - Reports detection performance using:
     - **mAP@50**
     - **mAP@50–95**

4. **Inference**
   - Runs predictions and generates annotated outputs (bounding boxes + class labels).

---

## Running the Notebook

### Prerequisites
- Python 3.9+
- Jupyter Notebook / Google Colab recommended
- GPU recommended for training (optional but faster)

### Install Dependencies
```bash
pip install ultralytics roboflow opencv-python
```
## Run

Open and execute the following notebook to train, evaluate, and run inference:

- `football_player_detection.ipynb`

---

## Results

Validation metrics from the trained YOLOv8 model:

- **mAP@50:** 0.922  
- **mAP@50–95:** 0.533  

These results indicate strong performance in accurately localizing and classifying football players across validation samples.

---

## Potential Applications

- Automated sports analytics, using player detection as a foundational component  
- Tactical analysis, such as formation and positioning insights when combined with tracking  
- Highlight generation and event analysis when extended to detect additional entities (e.g., ball, referees, goalposts)

---

## Future Improvements

- Extend to **multi-class detection** (ball, referees, goalkeepers, etc.)
- Integrate **player tracking** algorithms (e.g., ByteTrack, DeepSORT) for trajectory analysis
- Derive higher-level analytics such as **heatmaps, team separation, and possession estimation**
