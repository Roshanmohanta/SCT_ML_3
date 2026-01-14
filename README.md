# SVM Cat vs Dog Classifier

This project implements a Support Vector Machine (SVM) to classify images of cats and dogs

## Project Structure
- `CatDogSVM.ipynb`: The Jupyter Notebook containing the implementation, training, and testing of the SVM model.
- `PetImages/`: Directory containing the dataset (Cat and Dog subdirectories).

## Implementation Details
- **Algorithm**: Linear SVM using Hinge Loss and Gradient Descent.
- **Preprocessing**: 
    - Images resized to 64x64.
    - Converted to grayscale.
    - Flattened to 1D vectors.
    - Standardized (Z-score normalization).
- **No External ML Libraries**: The core SVM logic is implemented using only `numpy`.

## Usage
1. Ensure Python and the following libraries are installed:
   ```bash
   pip install numpy pillow matplotlib notebook
   ```
2. Open the notebook:
   ```bash
   jupyter notebook CatDogSVM.ipynb
   ```
3. Run all cells to train the model and see predictions.

## Results
The model achieves >50% accuracy on the test set using a simplified linear kernel on raw pixel data. 
