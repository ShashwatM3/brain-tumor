# 🧠 MRI Tumor Detection System

An AI-powered web application that uses deep learning to detect and classify brain tumors from MRI scans. Built with Flask and TensorFlow/Keras, this system provides real-time tumor classification with confidence scores through an intuitive and aesthetically pleasing interface.

## ✨ Features

- **AI-Powered Detection**: Uses a trained deep learning model to analyze MRI scans
- **Multi-Class Classification**: Detects and classifies four types of brain conditions:
  - Pituitary tumors
  - Glioma tumors
  - Meningioma tumors
  - No tumor (healthy)
- **Confidence Scoring**: Provides percentage-based confidence levels for predictions
- **Modern UI**: Beautiful glassmorphic design with smooth animations and gradients
- **Real-Time Processing**: Instant results upon image upload
- **Responsive Design**: Works seamlessly across desktop and mobile devices

## 🚀 Demo

Upload an MRI scan image, and the system will instantly analyze it to detect the presence and type of brain tumor with a confidence score.

## 🛠️ Technology Stack

- **Backend**: Flask (Python web framework)
- **ML Framework**: TensorFlow 2.18.0 & Keras 3.7.0
- **Image Processing**: Pillow, NumPy
- **Frontend**: HTML5, CSS3 with custom styling
- **Design**: Glassmorphism, gradient backgrounds, smooth animations

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

## 🔧 Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd brain-tumor
```

### 2. Create and activate a virtual environment

**On macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**On Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

This will install all necessary packages including:
- Flask 3.1.0
- TensorFlow 2.18.0
- Keras 3.7.0
- NumPy 2.0.2
- Pillow 11.1.0
- And other required dependencies

## 📂 Project Structure

```
brain-tumor/
├── main.py                      # Flask application and ML inference logic
├── requirements.txt             # Python dependencies
├── models/
│   ├── model.h5                # Trained brain tumor classification model
│   └── Multi-class Brain Tumor Classification.ipynb
├── templates/
│   └── index.html              # Main web interface
├── uploads/                    # Uploaded MRI images (created automatically)
└── sample_images/              # Sample MRI images for testing
```

## 🎯 Usage

### 1. Start the Flask server

```bash
python main.py
```

The application will start running on `http://127.0.0.1:5000/` by default.

### 2. Access the web interface

Open your web browser and navigate to:
```
http://localhost:5000
```

### 3. Upload an MRI scan

1. Click on "Select MRI Image" or drag and drop an image file
2. Choose an MRI scan from your computer (supports common image formats: JPG, PNG, etc.)
3. Click the "Upload and Detect" button
4. View the results with the classification and confidence score

## 🧪 Model Information

The classification model uses a deep learning architecture trained on MRI brain scan images to distinguish between:

- **Pituitary tumors**: Tumors that form in the pituitary gland
- **Glioma tumors**: Tumors that begin in the glial cells of the brain
- **Meningioma tumors**: Tumors that develop in the meninges
- **No tumor**: Healthy brain scans

**Model Details:**
- Input size: 128x128 RGB images
- Normalization: Pixel values scaled to [0, 1]
- Output: 4-class classification with softmax activation
- Format: HDF5 (`.h5`)

## 🎨 UI Features

The interface includes modern web design best practices:

- **Glassmorphism effects** with backdrop blur
- **Dynamic gradient backgrounds** with animated pulse effects
- **Smooth animations** for fade-in and hover interactions
- **Responsive layout** that adapts to different screen sizes
- **Custom-styled file upload** with gradient buttons
- **Professional typography** using Inter font family

## 📊 API Endpoints

### `GET /`
Returns the main application interface

### `POST /`
- **Description**: Uploads an MRI image and returns classification results
- **Content-Type**: `multipart/form-data`
- **Parameters**: 
  - `file`: MRI image file
- **Response**: Rendered HTML with prediction results and confidence score

### `GET /uploads/<filename>`
- **Description**: Serves uploaded image files
- **Parameters**: 
  - `filename`: Name of the uploaded file

## 🔒 Important Notes

- The model is trained on specific MRI scan datasets and should be used for educational purposes only
- This is **not a medical diagnostic tool** and should not replace professional medical advice
- Always consult with qualified healthcare professionals for medical diagnoses

## 🐛 Troubleshooting

### Issue: Module not found errors
**Solution**: Make sure you've activated the virtual environment and installed all dependencies:
```bash
source .venv/bin/activate  # On macOS/Linux
pip install -r requirements.txt
```

### Issue: Model file not found
**Solution**: Ensure the `models/model.h5` file exists in the project directory

### Issue: Port already in use
**Solution**: Change the port in `main.py`:
```python
app.run(debug=True, port=5001)  # Use a different port
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Improve documentation
- Enhance the ML model

## 📄 License

This project is available for educational and research purposes.

## 🙏 Acknowledgments

- TensorFlow and Keras teams for the ML framework
- Flask team for the web framework
- Medical imaging datasets used for model training

---

**⚠️ Disclaimer**: This application is for educational and research purposes only. It is not intended for clinical use or medical diagnosis. Always seek professional medical advice for health-related concerns.
