<<<<<<< HEAD
# Freelancer_Finder
=======
# Freelancer Finder - AI-Powered Freelancer Recommendation System

A complete web application that uses Machine Learning to recommend the most suitable freelancers based on job requirements, skills, and budget.

## 🚀 Features

- **Machine Learning Models**: Logistic Regression, Random Forest, Gradient Boosting, SVM, and Stacking Ensemble
- **Dimensionality Reduction**: PCA for improved performance
- **Dark Animated UI**: Modern, responsive design with smooth transitions
- **Interactive Dashboard**: Upload datasets, train models, and view results
- **Performance Visualization**: Confusion Matrix, ROC Curve, Precision-Recall charts
- **Real-time Predictions**: Get top freelancer recommendations with confidence scores

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Frontend**: HTML5, CSS3, JavaScript
- **ML Libraries**: scikit-learn, pandas, numpy
- **Visualization**: matplotlib, seaborn
- **UI**: Dark theme with CSS animations

## 📁 Project Structure

```
AIML Project/
├── backend/
│   ├── app.py                 # Main Flask application
│   ├── models/                # ML model storage
│   ├── templates/             # HTML templates
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   └── results.html
│   ├── static/                # Static assets
│   ├── uploads/               # Dataset uploads
│   ├── pkl_models/            # Trained model files
│   └── requirements.txt       # Python dependencies
├── frontend/
│   └── assets/                # Frontend assets
├── data/
│   └── freelancer_job_postings.csv  # Dataset
├── notebooks/
│   └── training_pipeline.ipynb      # ML pipeline demo
└── README.md
```

## 🔧 Installation & Setup

1. **Clone or download the project**
2. **Install Python dependencies**:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   python app.py
   ```

4. **Access the application**:
   - Open browser and go to `http://localhost:5000`
   - Login with credentials: `admin` / `password`

## 📊 Machine Learning Pipeline

1. **Data Preprocessing**: Clean data, handle missing values, feature extraction
2. **Feature Scaling**: StandardScaler for normalization
3. **Dimensionality Reduction**: PCA to reduce feature space
4. **Model Training**: Train 5 different ML models
5. **Model Evaluation**: Compare accuracy, precision, recall, F1-score
6. **Best Model Selection**: Automatically select highest performing model
7. **Prediction**: Generate freelancer recommendations with confidence scores

## 🎯 Usage

1. **Login**: Use admin/password to access dashboard
2. **Upload Dataset**: Upload CSV or PKL file with freelancer data
3. **Train Models**: Click "Train Models" to train all ML algorithms
4. **View Performance**: Generate and view model performance charts
5. **Get Predictions**: Find top freelancer matches for job requirements
6. **View Results**: Browse detailed freelancer recommendations

## 📈 Model Performance

The system trains and compares multiple models:
- **Logistic Regression**: Fast, interpretable baseline
- **Random Forest**: Ensemble method with feature importance
- **Gradient Boosting**: Advanced boosting algorithm
- **SVM**: Support Vector Machine with RBF kernel
- **Stacking Ensemble**: Meta-model combining all approaches

## 🎨 UI Features

- **Dark Theme**: Professional dark color scheme
- **Animations**: Smooth transitions and hover effects
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Interactive Modals**: Dynamic popups for results and training progress
- **Real-time Updates**: Live status updates during processing

## 🔍 Key Components

### Backend (app.py)
- Flask web server with RESTful API endpoints
- ML model training and prediction logic
- Data preprocessing and feature engineering
- Chart generation for performance visualization

### Frontend Templates
- **login.html**: Secure authentication page
- **dashboard.html**: Main control panel with upload and training
- **results.html**: Freelancer recommendations with detailed views

### Machine Learning
- Automated feature extraction from job descriptions
- PCA for dimensionality reduction (100-150 components)
- Cross-validation and model comparison
- Confidence scoring for predictions

## 🚀 Deployment

The application can be deployed on:
- **Local**: Run directly with `python app.py`
- **Cloud**: Deploy to AWS, Heroku, or similar platforms
- **Docker**: Containerize for consistent deployment

## 📝 API Endpoints

- `POST /login` - User authentication
- `POST /upload` - Dataset upload
- `POST /train` - Train ML models
- `POST /predict` - Get freelancer recommendations
- `GET /charts` - Generate performance charts

## 🎯 Future Enhancements

- Real-time model retraining
- Advanced NLP for job description analysis
- Integration with freelancer platforms
- A/B testing for recommendation algorithms
- User feedback incorporation

## 📄 License

This project is for educational and demonstration purposes.
>>>>>>> da1a5ae (Developed a Web based ML application to find freelancers)
