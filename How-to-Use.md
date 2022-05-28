# Access to a Domain Address
### Click here to use 기달리뷰 💁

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