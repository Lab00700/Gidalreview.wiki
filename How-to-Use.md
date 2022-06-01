# Access to a Domain Address
### Click here to use 기달리뷰 
### 💁 http://gidalreview.kro.kr:8080

<br>

# Make use of our project
Download our project
```
git clone https://github.com/Lab00700/Gidalreview.git
```
## Crawling Automation System
기달리뷰 automatically crawls the review of the URL entered by the user. The file written for crawling is as follows.

```
CrawlingAutomationSystem.py 
```
<br>

Install the chrome driver for automated crawling. <br>
> https://chromedriver.chromium.org/downloads
<br>

Save the path to chromedriver.exe.
```python
driver = webdriver.Chrome(r"C:\chromedriver.exe")
```
<br>

The number of reviews to be crawled can be determined by adjusting the page variable.
```python
page=1000
```
There are 10 review data per page. That is, the number of review searches is page*10. If you want to crawl 10,000 reviews, assign 1000 to the page.

<br>

## Review Analyzer
The file for data preprocessing is as follows:
```
kor_preprocessing.py
```

<br>

Use a model to predict star ratings in
```
predict.py
```
Use the Tfidf Vectorizer provided by sklearn.
```
from sklearn.feature_extraction.text import TfidfVectorizer
```
Extracts importance proportionally to the frequency of words appearing in the review and uses the model as input data for learning.
```python
tfidfVectorizer = TfidfVectorizer()
tfidf = tfidfVectorizer.fit_transform(review)
tfidf_df = pd.DataFrame(tfidf.toarray(), columns=tfidfVectorizer.vocabulary_)
```
<br>

Use a model to determine review events in
```
reviewEventClassification.ipynb
```
The model used a model that was finetuned with koelectra. You can build your model. <br>
Build a review event classifier through the model.
```python
koelectra_finetuned_model_dir = os.path.join('/content/drive/My Drive/',"koelectra-review-finetune.bin") 
tokenizer = AutoTokenizer.from_pretrained("monologg/koelectra-base-v3-discriminator")
model = AutoModelForSequenceClassification.from_pretrained("monologg/koelectra-base-v3-discriminator")
model.load_state_dict(torch.load(koelectra_finetuned_model_dir, map_location=torch.device('cpu')))
sentiment_classifier = pipeline('sentiment-analysis', tokenizer=tokenizer, model=model)
```
Now you can put the review data here.
```python
predict_result = sentiment_classifier(review)
```

<br>

Find the cosine similarity by averaging the word vectors.
``` 
findSimilarReview in views.py 
```

Build a model for vectorizing words.
```python
model = Word2Vec(sentences=tokenized_data, vector_size=100, window=2, min_count=5, workers=4, sg=1)
model.save('word2vec.model')
```

**make_doc_embed_list** is a function that calculates the vector value of the review by averaging the vector values of the words present in the review. <br>
**cosine_similarity** is provided by sklearn.
```python
document_embedding_list = make_doc_embed_list(model, tokenized_data)  # Find the average of a word vector
cosine_similarities = cosine_similarity(document_embedding_list, document_embedding_list)
```

Return new table with 2 similar reviews and each cosine_similarities
```python
new_table = pd.DataFrame(
    columns=['comment', 'star', 'preprocessing_comment', 'similar_comment_1', 'similarity_1', 'similar_comment_2','similarity_2'])
```

<br>


## Run through Django
In Gidalreview directory, runs a Command prompt(CMD) and enter the following:
```
cd Project
python manage.py runserver
```
After that, connect using the local host. <br>
> http://localhost:8000

<br>

The information you want to represent on the page is defined as a class and stored in the following file.
```
models.py
```
For example, information about restaurants where we crawled reviews is as follows.
```python
class Rest_Info(models.Model):
    class Meta:
        db_table = "Rest_Info"
    star_point = models.FloatField(null=True, default=0)
    star = models.CharField(max_length=10, default='')
    expected_star_point = models.FloatField(null=True, default=0)
    expected_star = models.CharField(max_length=10, default='')
    rest_name = models.CharField(max_length=100, default='')
    review_notice = models.CharField(max_length=1000, default='')
    pic = models.CharField(max_length=1000, default='')
```

Define the function you want to process in [views.py] with the return value.
```python
def home(request):
    if request.method == 'GET':
        review = eventModel.objects.all()
        return render(request, 'home.html')
```

Functions defined in [views.py] can be associated with the home page in [urls.py].
```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

You can express the return value of the home function in the html file. And you can check it at the following address.
> http://localhost:8000/home