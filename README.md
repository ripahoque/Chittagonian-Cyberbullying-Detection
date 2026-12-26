# Chittagonian Cyberbullying Detection Using Deep Learning

## Project Overview
This project focuses on detecting toxic and cyberbullying comments written in the Chittagonian dialect of Bangla using deep learning techniques. The system classifies social media comments into two categories: Toxic and Non-Toxic.

## Objectives
- Detect toxic and cyberbullying comments in Chittagonian dialect.
- Develop deep learning models for text classification.
- Compare the performance of RNN, LSTM, and BiLSTM models.
- Identify the best-performing model based on evaluation metrics.

## Dataset Information
- Total Comments: 5,046
- Language: Chittagonian Dialect of Bangla
- Data Type: Social Media Comments
- Classification:
  - 0 = Non-Toxic
  - 1 = Toxic / Cyberbullying

## Methodology
The project follows these steps:

1. Dataset Collection
2. Data Cleaning and Preprocessing
3. Text Tokenization
4. Sequence Padding
5. Train-Test Splitting (80:20)
6. Deep Learning Model Development
7. Model Training and Evaluation
8. Performance Comparison

## Deep Learning Models
Three deep learning architectures were implemented:

- Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)
- Bidirectional Long Short-Term Memory (BiLSTM)

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| RNN | 66.73% | 67.29% | 69.35% | 68.30% |
| LSTM | 51.68% | 51.68% | 100.00% | 68.15% |
| BiLSTM | 71.98% | 76.50% | 66.09% | 70.91% |

**Best Performing Model: BiLSTM**

The BiLSTM model achieved the highest accuracy of 71.98% and an F1-score of 70.91%.

*Note: The LSTM model predicted all test samples as Toxic, resulting in 100% recall but poor overall classification performance.*

## Evaluation Metrics
The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Technologies Used
- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Project Files
- `Cyberbullying_Detection.ipynb` – Complete implementation and model evaluation.
- `best_bilstm_model.keras` – Trained BiLSTM model.
- `tokenizer.pkl` – Saved tokenizer.
- `model_performance_comparison.csv` – Model comparison results.
- `bilstm_wrong_predictions.csv` – Error analysis results.

## Future Improvements
- Increase the dataset size.
- Improve detection of Chittagonian slang and dialect variations.
- Explore transformer-based models.
- Improve model performance through hyperparameter tuning.

## Author
Sharmin Ripa

## License
This project is intended for academic and research purposes.
