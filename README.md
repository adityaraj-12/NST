# NeuralArt — AdaIN Style Transfer

NeuralArt is a Flask web application that transfers the visual style of one image onto another using Adaptive Instance Normalization (AdaIN). It uses a pretrained VGG encoder and a trained decoder to create stylized images through a browser interface.

## Features

- Upload a content image and a style image
- Adjust style strength with an alpha slider
- Preview uploaded images and the generated result
- Download the stylized image
- View built-in example transformations
- Automatically select CUDA, Apple MPS, or CPU for inference

## How It Works

NeuralArt uses:

- A VGG-based encoder to extract image features
- AdaIN to align the content feature statistics with the style feature statistics
- A trained decoder to reconstruct the stylized image
- A Flask interface to accept uploads, run inference, and serve results

Style strength is controlled by interpolating between the content features and the stylized features:

```text
stylized_features = alpha * stylized_features + (1 - alpha) * content_features
```

An `alpha` value of `1.0` applies the full style. Lower values preserve more of the original content.

## Project Structure

```text
.
├── app.py                    # Flask application and inference routes
├── train.py                  # AdaIN decoder training script
├── requirements.txt          # Python dependencies
├── vgg_normalised.pth        # Pretrained VGG encoder weights
├── decoder.pth               # Trained decoder weights
├── optimizer.pth              # Saved optimizer state
├── Demo_IO_Images/
│   ├── i-p/                  # Demo input images
│   └── o-p/                  # Demo output images
├── content_data/             # Content images used for training
├── style_data/               # Style images used for training
├── templates/
│   └── index.html            # Web interface
├── utils/
│   ├── model.py              # VGG encoder and decoder architecture
│   └── utils.py              # Dataset, transforms, and AdaIN helpers
└── static/
    └── uploads/              # Uploaded and generated images
```

## Requirements

- Python 3
- PyTorch and torchvision
- Flask and Flask-WTF
- Pillow
- NumPy

See `requirements.txt` for the dependency versions.

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, activate it with:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Keep these model files in the project root:

- `vgg_normalised.pth`
- `decoder.pth`

## Run the Web Application

From the project root, run:

```bash
python app.py
```

The development server runs at <http://127.0.0.1:5001>.

To run with Gunicorn:

```bash
gunicorn app:app --bind 0.0.0.0:8000
```

## Using the Application

1. Open the application in a browser.
2. Upload a content image in PNG, JPG, or JPEG format.
3. Upload a style image in one of the same formats.
4. Adjust the alpha value to control style strength.
5. Select **Transfer Style**.
6. Preview or download the generated image.

Uploaded files and generated results are saved in `static/uploads/`.

## Training

`train.py` trains the decoder using AdaIN feature losses. Training datasets should contain JPG, JPEG, or PNG images.

Run training from the project root and provide paths for your datasets:

```bash
python train.py \
  --content_dir content_data \
  --style_dir style_data \
  --vgg vgg_normalised.pth \
  --experiment my_experiment \
  --epochs 10 \
  --batch_size 4
```

Training checkpoints and example outputs are written to:

```text
experiment/<experiment_name>/
```

The training script uses CUDA when available and otherwise selects Apple MPS. It does not currently fall back to CPU.

To resume training, provide both checkpoint paths:

```bash
python train.py \
  --resume \
  --decoder_path experiment/my_experiment/decoder_10.pth \
  --optimizer_path optimizer.pth
```

## Notes

- The application loads model checkpoints at startup.
- Inference automatically selects CUDA, Apple MPS, or CPU.
- `static/uploads/` is created automatically when the app starts.
- Demo routes serve files from `Demo_IO_Images/i-p/` and `Demo_IO_Images/o-p/`.
- The training script has machine-specific default paths. Override `--content_dir`, `--style_dir`, and `--vgg` when running it on another machine.
