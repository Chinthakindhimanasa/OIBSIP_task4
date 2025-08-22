# 📧 Email Spam Detection with Machine Learning

This project uses Python and machine learning to build a **Spam Detector** that classifies emails (or text messages) as **Spam** or **Ham** (not spam). It also includes a variety of **visualizations** to explore the dataset.

---

## 📁 Dataset

The dataset used is [`spam.csv`](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset), which contains SMS messages labeled as **spam** or **ham**.

---

## 💡 Features

- Preprocessing and analysis of the dataset
- Machine Learning model using **Naive Bayes**
- Evaluation with **confusion matrix**
- 20+ visualizations including:
  - Bar charts
  - Pie charts
  - Histograms
  - Word clouds
  - KDE plots
  - Violin and box plots
  - Bubble and scatter plots
  - Heatmaps and more

---

## 🧪 Libraries Used

- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `wordcloud`

Install required packages with
:git clone https://github.com/yourusername/spam-email-detector.git
cd spam-email-detector
📊 Visualizations Preview

Here are just a few of the visualizations included:

📦 Count of spam vs ham messages

📏 Distribution of message lengths

🧠 WordClouds of most common words in spam and ham

📈 Rolling average of message length

📊 Stacked bar by message length range

📉 KDE and histogram plots

🎯 Confusion matrix of the model

🤖 Model

Uses CountVectorizer for feature extraction

Multinomial Naive Bayes for classification

Achieves good accuracy with simple preprocessing

📁 Folder Structure
📦 spam-email-detector/
│
├── spam.csv                  # Dataset
├── visualizations/           # All generated charts and plots
├── models/                   # Trained models (optional)
├── notebooks/                # Jupyter notebook version
├── src/                      # Python scripts
├── README.md                 # Project description
└── requirements.txt          # Dependencies

🧠 Credits

Dataset: UCI SMS Spam Collection

Inspired by simple ML classification projects

🛡️ License

This project is open source and available under the MIT License
.

⭐ Star this repo if you find it helpful, and feel free to contribute!


---

Let me know if you want a sample `requirements.txt`, `.gitignore`, or `LICENSE` file too.



```bash
pip install pandas matplotlib seaborn scikit-learn wordcloud
