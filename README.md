# Cat Face Detection (YOLOv8)
**IT-Högskolan – Python for AI Development**  
**Linnea Sjöberg – May 2025**

This project trains an object detection model to **find cat faces in images** and draw a **bounding box** around them.

## What’s included
- `catfacedetection-LinneaSjoberg.ipynb` — the full workflow (data download, filtering, training, evaluation, and inference).

## Data (high level)
The project uses the Kaggle dataset **Cat Faces Detection** (cat images with bounding-box labels).  
To improve label quality, the notebook filters annotations and keeps only higher-quality sources:
- `manual`
- `prediction-changed`
- `prediction`

It also tests the trained model on a separate Kaggle dataset (**Cat Individuals**) for additional qualitative checks.

## Model
- **YOLOv8** (Ultralytics)
- Trained as an object detector (cat face = 1 class)

## How to run (Colab)
1. Open `catfacedetection-LinneaSjoberg.ipynb` in **Google Colab**.
2. Run the cells top-to-bottom.
3. The notebook will:
   - install dependencies (Ultralytics),
   - download datasets via `kagglehub`,
   - create train/val/test splits,
   - train and evaluate the model,
   - run inference and save example predictions.

## Results (from the notebook)
The final model achieves very high performance on the test split (roughly **~99% precision/recall**), with the main improvement area being even more accurate box placement.

## Notes
- Datasets are downloaded from Kaggle inside the notebook. Please follow the datasets’ license terms.

