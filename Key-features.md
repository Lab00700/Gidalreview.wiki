
# Crawling automation system

The crawling automation system is a system created by us to collect large amounts of data, and collects information on restaurants, reviews, and stars on the Yogiyo website entered through the Chrome Driver, and stores them in the database according to predetermined classification criteria such as image status, franchise status, and star rating.

- yogiyo review crawling using selenium and beautifulSoup

- Total 50000 review about 20 population stores.


### Crawling Target Data 
#### [Store Information]
- Name
- Total Horoscope(Recommended, taste, quantity, delivery)
- Review Event Notice(CEO’s Notification)

#### [Review]
- Star Rating for each Review (taste,quantity, delivery)
- Review Content
- Order menu
- Date

<br>
<br>

# Review analyzer
The review analyzer brings restaurant information and reviews stored in the database to process natural language using a pre-produced word dictionary, and gives predictive ratings, possibility of participating in review events, and keyword analysis results through implemented models and algorithms.

<br>

### [Finding Similar reviews]

![similar_review](https://user-images.githubusercontent.com/65732337/145998438-064baafa-a10b-4052-b140-7020dc5951d1.PNG)

The process of obtaining similar reviews is as follows.

1. Vectorize the tokenized word through the Word2Vec technique.

2. Calculate the average of word vectors through the Document embedding technique.

3. Find cosine similarity between reviews.

4. Sort in order of high similarity.

<br>


### [Star ratings prediction model]

![star_prediction](https://user-images.githubusercontent.com/65732337/145998443-69e14758-b73e-4623-9cd2-ff9809e1aa89.PNG)

We checked which words were detected in each review to derive the prediction star ratings of the review, and how often each word was used. 

Based on restaurants, based on categories, franchises were classified and extracted into DB files in consideration of a total of three cases based on categories, and 13,337 words could be identified in a total of 50,000 reviews.

The word dictionary was created using TF-IDF techniques.

<br>

### [Review Event Prediction Model]

![review_event_prediction](https://user-images.githubusercontent.com/65732337/145998317-7bdfbf42-1fe5-4445-ba37-df6dea7d2614.png)

By predicting the participation in the review event as high and low, a filtering function and alignment function were implemented that only the selected prediction results can be viewed using the prediction results.

Collect 1,600 pieces of data each that participated in and did not participate in the review event.

It collects data by directly determining whether to participate in the review event.

Train the KoELECTRA model with the collected data.

<br>


### [Review visualization]
Using the Matplotlib library provided by Python.

We implemented a bar graph representing key keywords through the frequency of keywords. 
In addition, the frequency of keywords was analyzed from the review data collected using the WordCloud library and visualized in cloud form. 

Review data only extract nouns using the Open-Korea-Text Library, a preprocessing morpheme analyzer. After that, the frequency of each keyword was measured, stored in the form of a dictionary, and visualized.

