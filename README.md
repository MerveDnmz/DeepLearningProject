# Federated CNN + Encrypted Inference with Microsoft SEAL

## Installation

```bash
pip install -r requirements.txt
```

## Directory Structure

project_root/
│
├── data/
│   └── README.md
├── models/
├── notebooks/
├── src/
│   └── FHECompatibleCNN.py
├── requirements.txt
└── README.md

## Data

The dataset is automatically downloaded using `ucimlrepo`.  
If you want to use your own data, place it in the `data/` folder and update the code accordingly.

## Training & Inference

To train and evaluate the model, run:

```bash
python src/FHECompatibleCNN.py
```

## File Descriptions

- `src/FHECompatibleCNN.py`: Main implementation for federated training and encrypted inference.
- `requirements.txt`: List of required Python libraries.
- `data/`: (Optional) Place your own data here.
- `models/`: (Optional) Saved model weights/checkpoints.

## Hardware Requirements

- Recommended: Modern CPU (Intel/AMD)
- Optional: GPU for faster Keras training (not required for SEAL)
- RAM: At least 8GB
- No special hardware (TPU/GPU) required for SEAL, but training is faster with GPU.