# White Pixel Coordinate Prediction using Deep Learning

## Problem Statement
Predict the (x, y) coordinate of the single white pixel (value = 255) in a 50x50 grayscale image using a deep learning regression model.

## Approach
- Generated synthetic dataset with one white pixel per image.
- Built CNN-based regression model to predict (x, y) coordinates.
- Output layer predicts 2 continuous values (x, y).

## Dataset Rationale
- Synthetic images allow unlimited training samples.
- Uniform random pixel placement avoids bias.
- Normalized pixel values for better model performance.

## Model Details
- Conv2D + ReLU
- MaxPooling
- Flatten → Dense → Output Layer (2 neurons)
- Loss: Mean Squared Error (MSE)
- Optimizer: Adam

## Results
Example:

True Coordinate  : [32, 15]  
Pred Coordinate  : [32.49, 14.24]

Graphs included:
- Training Loss Curve (`training_loss.png`)
- Ground Truth vs Predicted Coordinates (`prediction_vs_truth.png`)

## Dependencies


## How to Run
1. Open and run `Predicting_White_Pixel_Position_Using_Deep_Learning.ipynb`
2. Load model `pixel_xy_reg_model.h5` if needed
3. Check predictions and plots

## Files Included
- Notebook: `Predicting_White_Pixel_Position_Using_Deep_Learning.ipynb`
- Model: `pixel_xy_reg_model.h5`
- Graphs: `training_loss.png`, `prediction_vs_truth.png`
- `requirements.txt` and `README.md`
