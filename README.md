# Simple Sign Language Detector

Real-time sign language gesture detection using a pre-trained convolutional neural network (CNN) model and your webcam.

This project loads a Keras model (`Model/keras_model.h5`) and uses OpenCV to capture your webcam feed, process a region of interest, and display the recognized sign with its confidence score — all in real time.

## Introduction

Sign language is a vital communication tool for the deaf and hard-of-hearing community. This project demonstrates a simple, accessible approach to automatic sign language recognition: a lightweight CNN model classifies a hand gesture shown in front of the camera, and the result is displayed instantly on screen.

The application uses a **prediction buffer** to smooth out results and avoid flickering, and a color-coded confidence indicator to show how sure the model is about each prediction.

## Features

- **Real-time detection** — recognizes gestures instantly from your webcam feed
- **Confidence indicator** — shows the model's confidence level for each prediction (green = confident, orange = uncertain)
- **Smooth predictions** — a rolling buffer filters out flickering and inconsistent results
- **Visual feedback** — a clearly marked green ROI box shows exactly where to place your hand
- **Mirror effect** — the feed is flipped horizontally so your hand moves naturally, as if looking in a mirror
- **Auto model loading** — uses `tf-keras` for compatibility with the pre-trained model, and auto-installs it if missing

## Detected Signs

The model is trained to recognize the following 7 signs:

| # | Sign        |
|---|-------------|
| 0 | Hello       |
| 1 | I love you  |
| 2 | No          |
| 3 | Okay        |
| 4 | Please      |
| 5 | Thank you   |
| 6 | Yes         |

## Technologies Used

- **Python** — core programming language
- **TensorFlow / Keras** — deep learning framework used to run the pre-trained model
- **Google Teachable Machine** — used to train the classification model
- **tf-keras** — legacy Keras compatibility layer required to load the model
- **OpenCV (cv2)** — webcam capture, image preprocessing, and on-screen rendering
- **NumPy** — array manipulation and prediction post-processing
- **cvzone + MediaPipe** — hand tracking (used in the data collection script)

## Project Structure

```
Simple Sign Language Detection/
├── Model/
│   ├── keras_model.h5      # Pre-trained Keras model (224x224 input)
│   └── labels.txt          # Class labels for the model
├── datacollection.py       # Capture training images for your own dataset
├── test.py                 # Main real-time detection script
└── requirements.txt        # Python dependencies
```

## Prerequisites

- **Python 3.8 or newer**
- A working **webcam** (built-in or USB)
- Internet connection (only needed for the initial package installation)

## How to Start

### 1. Clone or download the project

Download and extract the project files to a folder of your choice, then open a terminal in that folder.

### 2. (Recommended) Create a virtual environment

On **Windows (PowerShell)**:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

On **macOS / Linux**:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
```

> **Note:** Installing `tensorflow` may take a few minutes.

### 4. Run the detector

```bash
python test.py
```

The script will load the model and open a window showing your webcam feed. If `tf-keras` is not installed, the script will install it automatically on first run.

## Usage

1. A window will open showing your webcam feed.
2. Position your hand inside the **green rectangle** in the top-right corner.
3. Perform one of the sign language gestures and hold it steady.
4. The detected sign and its confidence percentage are shown in the info panel on the left.
5. Press the **'q'** key to quit.

### Understanding the confidence display

- **Green text** — prediction is confident (confidence above 75%)
- **Orange text with a (?) marker** — low confidence; the model is unsure

## Data Collection (Optional)

If you want to train or extend the model, `datacollection.py` lets you capture training images of your hand gestures using MediaPipe hand tracking. Images are cropped to the hand, resized, centered on a white canvas, and saved automatically.

To use it:

1. **Change the save folder** — the script currently contains a hardcoded macOS path on line 13:

   ```python
   folder = "/Users/jhonm/Desktop/Simple Sign Language Detection/Data/Hello"
   ```

   Replace it with the path where you want to save your images, e.g.:

   ```python
   folder = "Data/Hello"
   ```

   Create a separate folder for each sign you want to collect.

2. **Run the script:**

   ```bash
   python datacollection.py
   ```

3. Show your hand in the preview windows and press the **'s'** key to save each captured frame. A counter prints each time an image is saved.

4. Use the collected images to train your own model (e.g. with a service like Teachable Machine), then replace `Model/keras_model.h5` and `Model/labels.txt` with your new model and labels.

## Model Information

- **Model file:** `Model/keras_model.h5`
- **Labels file:** `Model/labels.txt`
- **Input size:** 224 × 224 pixels
- **Classes:** 7 sign language gestures
- **Type:** Convolutional neural network (CNN), trained with Google Teachable Machine
- **Export:** Standard Teachable Machine Keras export (`.h5` model + `.txt` labels)

## Tips for Best Results

- Make sure you have **good, even lighting**
- Keep your hand **clearly visible** inside the green box
- **Hold the gesture steady** for a moment before expecting a result
- Try to match the gestures used during model training
- Avoid **busy or cluttered backgrounds** when possible

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "ERROR: Could not open webcam!" | Make sure your webcam is connected, not being used by another app, and that camera permissions are granted. |
| `tf-keras` import error | The script attempts to install it automatically. If that fails, run `pip install tf-keras` manually. |
| `No module named 'mediapipe'` | Required for `datacollection.py`. Install it with `pip install mediapipe`. |
| Model always predicts the same sign | Retrain the model with more varied training images per sign. |

## License

This project is provided for educational purposes. Feel free to use and modify it for your own projects.
