# Image Text Recognition

Extract printed text from images using Microsoft's TrOCR transformer model.

## Features

- Transformer-based OCR using `microsoft/trocr-base-printed`
- Command-line usage: pass any image path and get the detected text
- Runs on CPU, no GPU required

## Tech Stack

- Python
- Hugging Face Transformers
- PyTorch
- Pillow

## Installation

```bash
git clone https://github.com/wajahat8210/Image-Text-Recognition.git
cd Image-Text-Recognition
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash
python app.py path/to/image.png
```

The model downloads automatically on the first run.

## Limitations

TrOCR works best on cropped images that contain a single line of printed text. Full-page documents should be split into lines first.

## Project Structure

```
Image-Text-Recognition/
├── app.py
├── requirements.txt
└── README.md
```
