***

# 기달리뷰 Project  
**'기달리뷰' implies that we will improve the review, so wait!**
***

### Member information 
 
* 문병윤 bymun9@gmail.com  
* 박윤재 zerglisk123@naver.com  
* 임채윤 lcu1027@gmail.com  
* 장지아 ghdwndi013@gmail.com

***
## Team meeting schedule 
* During the semester 1: Every Wednesday at 7pm, every Sunday at 9pm
* During the semester 2: Every Monday at 6pm, every Friday at 5pm

***
## Overview  
### This project is a graduation project from the Department of Software at Gachon University.  
  
As the untact culture increased in the aftermath of COVID-19, the delivery service naturally expanded significantly.  
The number of companies registered in the delivery app has increased, and the number of customers who receive food by ordering has also increased.
However, this is causing problems such as black consumers and review agencies.  
All delivery app users, including self-employed people, are confused.  
The opinion that the review system of delivery app platforms needs to be fundamentally improved is popping up everywhere.    

In a delivery app that has grown with the advantage of being able to trust and order after seeing 'reviews', the fact that reviews cause problems is a big blow to the growth of delivery apps.    

Therefore, we propose a review improvement system to solve the problems of companies and consumers who use delivery apps.

***

## IDEA
* Extract words in reviews   
Extract words that indicate participation in events from reviews
* Extract words in notice  
Extract the menu paid as a service from the notice for each company
* Image analysis through OCR   
Image analysis indicating that it is a service payment item
* Sentiment analysis  
Evaluate reliability through sentiment analysis of each review

***

## Objective
Based on the ideas presented above, the goal of our project is to build a review improvement system that only provides credible reviews.

***

## Deployment plan
We plan to provide it to users through two methods.  
* PC program using Python language 
* Mobile app

***

## Expected effect
Due to the system we will build in the future, both the psychological burden and the cost burden of review events and rating terrorism experienced by companies will be reduced,
Consumers expect to use delivery apps more quickly and accurately through credible reviews and ratings.

***
## Implementation

### Crawling

yogiyo review crawling using selenium and beautifulSoup

Total 4000 review about 4 population stores.


Crawling Target Data

[Store Information]
- Name
- Total Horoscope(Recommended, taste, quantity, delivery)
- Review Event Notice(CEO’s Notification)

[Review]
- Star Rating for each Review (taste,quantity, delivery)
- Review Content
- Order menu


***
### Preprocessing

Using pykospacing library ( spacing preprocessing )

Removed all special characters like emotions.


***
### Analyze word frequency

Using the Okt(Open Korean Text) class from the KoNLPy library

The review was tokenized using a Korean morpheme analyzer. 

To determine the frequency of words, the top words were visualized through bar graphs.

Result -> Five words were selected to imply participation in the review event and calculated the frequency at which each word appeared out of 4000 reviews. 
As a result, you can see 523 words in total


***
### Review Sentiment Analysis

We used the BERT model and the koBERT model to sentiment analysis of 4000 collected data.

Result -> accuracy was very high at 96%, but the test sentence showed that the result was not properly trained. 

There are too many differences in the proportion of negative and positive data (too few negative data).


***
### Photo anlaysis

Using Tesseract OCR

Target Image : with "서비스 왔어요" stickers


image preprocess :

- Using OpenCV

- Using canny to divide regions according to image shading

- Cut only the area with review stickers

- Using adaptiveThreshold

- Noise cancellation using Gaussian filters

- Morphology operations CLOSE and OPEN to eliminate secondary noise

- Change value of blocksize (repeat)

Result -> It has been confirmed that "서비스 왔어요" is correctly recognized when blockSize is between 429 and 451.

it is necessary to recognize and designate review event participation stickers in the original photo and separate them separately.
***


