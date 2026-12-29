# SMS spam classifier with PyTorch

TF-IDF features and a neural network with batch normalisation, dropout and early stopping, trained on the SMS Spam Collection.

Test results: accuracy 0.988, spam precision 0.959, recall 0.949, F1 0.954.

## Run
    pip install -r requirements.txt
    jupyter notebook spam_classifier.ipynb

## Limitations
Trained on old English SMS. In the demo, a loan scam message was wrongly marked as not spam.
