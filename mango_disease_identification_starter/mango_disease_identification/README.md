# MangoCare – Mango Leaf Disease Identification

A student portfolio project prototype for uploading mango leaf images and, after model training, classifying them with a TensorFlow/Keras image model.

## Current status

- [x] Flask website and image-upload flow
- [x] Image type and size validation
- [x] Result page with uploaded image preview
- [ ] Collect and verify a suitable mango-leaf dataset
- [ ] Train and evaluate the image classification model
- [ ] Connect the trained model and test predictions

**Important:** Until a trained model is placed in `models/mango_model.keras` with matching class names in `models/class_names.txt`, the app will explicitly say that the model is not ready. It does not invent disease predictions.

## Run locally (Windows / VS Code)

1. Install Python 3.10 or 3.11.
2. Open this folder in VS Code.
3. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

4. Install dependencies:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Start the website:

   ```powershell
   python app.py
   ```

6. Open `http://127.0.0.1:5000` in your browser.

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal, then activate again.

## Expected model files

The app looks for:

- `models/mango_model.keras`
- `models/class_names.txt` (one class name per line, in the same order as the model output)

The model must accept RGB images resized to 224 × 224 and output one score per class. The preprocessing used by the app scales pixel values to 0–1. Training must use the same preprocessing.

## Safety and limitations

This is an educational prototype, not a validated agricultural diagnostic tool. Image quality, lighting, dataset coverage, and field conditions can affect results. Farmers should consult a qualified agricultural expert before taking action.
