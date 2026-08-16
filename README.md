# SafeSpaces 🛡️

A Machine Learning web application for **cyberbullying detection**, built with Python, NLTK, and Streamlit.

## 📌 Overview

SafeSpaces analyzes text input and predicts whether it contains cyberbullying/toxic content, aiming to help create safer online spaces. It combines NLP-based text preprocessing (NLTK) with a trained ML model, served through an interactive Streamlit web app.

## ✨ Features

- Text preprocessing and cleaning using NLTK
- ML-based classification of text as cyberbullying / non-cyberbullying
- Interactive, easy-to-use Streamlit web interface
- Pre-trained model loaded via Pickle for fast predictions

## 🛠️ Tech Stack

- **Language:** Python
- **NLP:** NLTK
- **ML Model Serialization:** Pickle
- **Web App:** Streamlit
- **Frontend:** HTML5, CSS3
- **Deployment:** Streamlit Cloud

## 📂 Project Structure

```
SafeSpaces/
├── .streamlit/          # Streamlit app configuration
├── Dataset/             # Dataset(s) used for training
├── icons/               # Icons/images used in the app UI
├── pages/               # Additional Streamlit pages (multi-page app)
├── pickle/              # Serialized/trained model files
├── SafeSpaces.py        # Main Streamlit application entry point
├── requirements.txt     # Project dependencies
└── README.md
```

## ⚙️ Installation

1. Clone the repository
   ```bash
   git clone https://github.com/lavanya0506/SafeSpaces.git
   cd SafeSpaces
   ```

2. Create a virtual environment (optional but recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

4. Download required NLTK resources
   ```bash
   python -m nltk.downloader punkt stopwords wordnet
   ```

## 🚀 Usage

Run the Streamlit app locally:

```bash
streamlit run SafeSpaces.py
```

Then open the local URL shown in your terminal (typically `http://localhost:8501`) to use the app in your browser.

## 📊 Dataset

Training data is available in the [`Dataset/`](./Dataset) folder.
*(Add a short note here on the dataset's source and what it contains, e.g., labeled social media comments used to train the classifier.)*

## 🌐 Live Demo

*(If deployed on Streamlit Cloud, add the live app link here, e.g.: https://safespaces.streamlit.app)*

## 🔮 Future Improvements

- Support for multilingual text detection
- Improve accuracy with transformer-based models (e.g., BERT)
- Real-time moderation integration for social platforms
- Expand dataset for better generalization

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 👤 Author

**Lavanya Chaudhary**
- GitHub: [@lavanya0506](https://github.com/lavanya0506)
- LeetCode: [lavanyachaudhary1312](https://leetcode.com/u/lavanyachaudhary1312)
