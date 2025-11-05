# MediPrice AI - Pharmaceutical Price Prediction

This project is a data science application that predicts pharmaceutical prices using machine learning. It utilizes a Random Forest model to provide accurate price predictions based on various features of pharmaceutical products.

## Project Structure

- `app.py`: The main application file containing the Flask web application
- `Indian_Pharmaceuticals.ipynb`: Jupyter notebook containing the data analysis and model development process
- `model_features.pkl`: Pickle file containing the preprocessed features for the model
- `rf_model.pkl`: Pickle file containing the trained Random Forest model
- `requirements.txt`: List of Python dependencies required for the project

## Setup Instructions

1. Clone the repository:
```powershell
git clone https://github.com/maitrisavaliya/MediPrice-AI.git
```

2. Create a virtual environment (recommended):
```powershell
python -m venv venv
.\venv\Scripts\activate
```

3. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Run the Flask application:
```bash
python app.py
```

2. Open your web browser and navigate to the local server address shown in the terminal (typically `http://localhost:5000`)

3. Enter the required pharmaceutical product details in the form to get price predictions

## Model Information

The project uses a Random Forest model trained on Indian pharmaceutical data. The model takes into account various features of pharmaceutical products to predict their prices accurately.

## Large Files (.pkl)

This project contains large pickle files that are handled using Git Large File Storage (Git LFS). To work with these files:

1. Install Git LFS on your system
2. Pull the repository with LFS support

For more information about handling large files, see the Git LFS section below.

## Contributing

If you'd like to contribute to this project, please fork the repository and create a pull request with your proposed changes.

## License

MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
