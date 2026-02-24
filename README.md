# 🌿 Plant Disease Prediction System

A deep learning-based web application that classifies plant diseases from leaf images using Convolutional Neural Networks (CNN). The system can identify **38 different classes** of plant diseases and healthy conditions across multiple plant species from the PlantVillage dataset.

## 🎯 Features

- **Multi-class Classification**: Identifies 38 different plant disease/healthy classes
- **Web Interface**: User-friendly Streamlit interface for image upload and prediction
- **Deep Learning Model**: Custom CNN architecture built with TensorFlow/Keras
- **Real-time Prediction**: Instant disease classification from uploaded images
- **High Accuracy**: Trained on the comprehensive PlantVillage dataset

## 🌱 Supported Plants & Diseases

The model can identify diseases in the following plants:
- **Apple**: Apple Scab, Black Rot, Cedar Apple Rust, Healthy
- **Blueberry**: Healthy
- **Cherry**: Powdery Mildew, Healthy
- **Corn (Maize)**: Cercospora Leaf Spot, Common Rust, Northern Leaf Blight, Healthy
- **Grape**: Black Rot, Esca (Black Measles), Leaf Blight, Healthy
- **Orange**: Haunglongbing (Citrus Greening)
- **Peach**: Bacterial Spot, Healthy
- **Pepper (Bell)**: Bacterial Spot, Healthy
- **Potato**: Early Blight, Late Blight, Healthy
- **Raspberry**: Healthy
- **Soybean**: Healthy
- **Squash**: Powdery Mildew
- **Strawberry**: Leaf Scorch, Healthy
- **Tomato**: Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Tomato Mosaic Virus, Tomato Yellow Leaf Curl Virus, Healthy

## 🛠️ Tech Stack

- **Python** - Programming language
- **TensorFlow/Keras** - Deep learning framework
- **Streamlit** - Web application framework
- **NumPy** - Numerical computing
- **Pillow (PIL)** - Image processing
- **Matplotlib** - Data visualization
- **Kaggle API** - Dataset download

## 📁 Project Structure

```
plant_disease_prediction/
├── app/
│   ├── main.py                          # Streamlit web application
│   ├── class_indices.json               # Class label mapping
│   └── trained_model/
│       ├── plant_disease_prediction_model.h5
│       └── trained_model_link.txt       # Model download link
├── model_training_notebook/
│   ├── Plant Disease Prediction - CNN - Image Classifier.ipynb
│   ├── kaggle.json                      # Kaggle API credentials (not in repo)
│   └── plantvillage dataset/            # Dataset folder (not in repo)
├── test_images/                         # Test images for prediction
├── myenv/                               # Virtual environment (not in repo)
├── .gitignore
└── README.md
```

## ⚙️ Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Git

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/plant_disease_prediction.git
   cd plant_disease_prediction
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv myenv
   ```

3. **Activate the virtual environment**
   - Windows:
     ```bash
     myenv\Scripts\activate
     ```
   - Linux/Mac:
     ```bash
     source myenv/bin/activate
     ```

4. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

5. **Download the trained model**
   - The trained model (`.h5` file) is not included in the repository due to its size
   - Download it from the link provided in `app/trained_model/trained_model_link.txt`
   - Place the `plant_disease_prediction_model.h5` file in the `app/trained_model/` directory

## 🚀 Usage

### Running the Web Application

1. **Activate the virtual environment** (if not already activated)
   ```bash
   myenv\Scripts\activate
   ```

2. **Navigate to the app directory and run Streamlit**
   ```bash
   cd app
   streamlit run main.py
   ```

3. **Access the application**
   - Open your browser and go to: `http://localhost:8501`

4. **Make predictions**
   - Upload a plant leaf image (JPG, JPEG, or PNG)
   - Click the "Classify" button
   - View the predicted disease/health status

## 📊 Model Training

The model training process is documented in the Jupyter notebook located at:
`model_training_notebook/Plant Disease Prediction - CNN - Image Classifier.ipynb`

### Training Steps:

1. **Setup Kaggle API**
   - Create a Kaggle account and generate API credentials
   - Place `kaggle.json` in the `model_training_notebook/` directory

2. **Download Dataset**
   ```python
   # The notebook includes code to download the PlantVillage dataset
   # Dataset will be extracted to: model_training_notebook/plantvillage dataset/
   ```

3. **Data Preprocessing**
   - Images are resized to 224x224 pixels
   - Pixel values normalized to [0, 1] range
   - 80-20 train-validation split using `ImageDataGenerator`

4. **Model Architecture**
   - Custom CNN architecture
   - Multiple convolutional and pooling layers
   - Dropout for regularization
   - Softmax activation for multi-class classification

5. **Training Configuration**
   - Loss function: Categorical Cross-Entropy
   - Optimizer: Adam
   - Metrics: Accuracy
   - Reproducible training with seeded randomness

6. **Export Artifacts**
   - Trained model saved as `.h5` file
   - Class indices saved as JSON for label mapping

## 📈 Model Performance

The model is trained on thousands of images from the PlantVillage dataset, achieving high accuracy in classifying plant diseases. Training and validation metrics are visualized in the Jupyter notebook.

## 🔧 Configuration

### Model Input Requirements
- **Image Size**: 224 x 224 pixels
- **Color Channels**: 3 (RGB)
- **Format**: JPG, JPEG, or PNG

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- **PlantVillage Dataset**: Thanks to the PlantVillage project for providing the dataset
- **Kaggle**: For hosting the dataset and providing platform for data science

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Note**: This project is for educational and research purposes. For accurate plant disease diagnosis, consult agricultural experts.
