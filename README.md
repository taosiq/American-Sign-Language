# American Sign Language Recognition (YOLOv8)

Detects and classifies American Sign Language hand signs in images and video with a YOLOv8 object-detection model. Built as the Digital Image Processing course project at NUST.

## What's in this repo

| File | Contents |
|---|---|
| [`model.ipynb`](model.ipynb) | Downloads the dataset from Roboflow and trains YOLOv8s on it |
| `Blue and Pink Professional Business Strategy Presentation.pptx` | Project presentation: problem, approach and results |

## Approach

- **Dataset:** a custom ASL hand-sign dataset labelled on Roboflow (`asl-nzdfr`, version 7) and exported in YOLOv8 format.
- **Model:** YOLOv8s (Ultralytics) pre-trained on COCO and fine-tuned for 25 epochs at 800×800 with a batch size of 16.
- **Output:** a bounding box and a letter label for each detected hand sign.

## Running it

1. Install the libraries:

   ```bash
   pip install ultralytics roboflow
   ```

2. Get a Roboflow API key and set it as an environment variable:

   ```bash
   export ROBOFLOW_API_KEY=your-key      # macOS / Linux
   setx ROBOFLOW_API_KEY your-key        # Windows
   ```

3. Run `model.ipynb` to download the dataset and train the model. The weights are saved to `runs/detect/train/weights/best.pt`.

4. Run the trained model on your webcam:

   ```bash
   yolo predict model=runs/detect/train/weights/best.pt source=0 show=True
   ```

## Tech stack

Python, Ultralytics YOLOv8, PyTorch, Roboflow, Jupyter.
