![review_sentiment_analysis_model](https://user-images.githubusercontent.com/52379950/108626210-62689380-7492-11eb-8126-b722466a4099.png)

- ### ``` review_sentiment_analysis.ipynb```:

Load crawled reviews from e-commerce platform.  ```assets/review_sentences_with_sentiment.csv``` was used to train this model.

> ``` review_sentences_with_sentiment.csv```: This is a sentence-by-sentence dataset of the shirt reviews crawled from Amazon. It has approximately 15,000 review sentences.
Sentiment labeling of each review was done as a preprocessing.

**Preprocessing**
- Cleaning the Corpus
- Lemmatization 
- Tokenizing Data
- Removing Stopwords
- One-hot Encoding
- Data Splitting : 20% of data is used as a test set
- Integer Encoding
- Padding

**Model Development**

 We developed a model that analyze sentiment of reviews, and labels positive, negative, and neutral. 
 
 Label sentiment as ```0: neutral / 1: positive / 2: negative```.
 
Use sequential model and add LSTM layers to train model. There should be 3 outputs at the end. Therefore I added a layer with 3 outputs at the end.

Since it is a single label multi classification, softmax is used as the activation function of the last layer, and categorical_crossentropy is used as the loss function. 

If validation_loss does not decrease more than 5 times, it is considered a sign of overfitting and terminates model training early.

-----

- ### ``` review_sentiment_analysis_model.h5```:

It is a model developed with ```review_sentiment_analysis.ipynb```.

While training, the model with the highest accuracy for the validation set was saved.

-----

- ### ``` tokenizer.pickle```: 
This is a tokenizer made by ``` review_sentiment_analysis.ipynb```.

----

- ### ``` review_sentiment_prediction.ipynb```:

It is a module that predicts sentiment for reviews that have been crawled.

**Preprocessing**
- Cleaning the Corpus
- Lemmatization 
- Tokenizing Data
- Removing Stopwords
- One-hot Encoding
- Integer Encoding
- Padding

**Prediction**

Use ``` review_sentiment_analysis_model.h5``` to predict the sentiment of the review.
