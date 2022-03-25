
![system_structure](https://user-images.githubusercontent.com/65732337/145998326-a4d8ce13-4e3d-4356-ad6a-b46b0cc3a348.PNG)

It's the overall structure of the "기달리뷰" system. 

The system consists of a crawling automation system, a web server, a database, a review analyzer, and a web page. 

The web server is a Linux-based web server built with Raspberry Pi, and we have built an online public development environment for developers using Real VNC.

FTP servers built on web servers help you analyze reviews and access data to provide users.

The user enters the URL of the company that wants to analyze the review through the web browser. 

The web page data of the URL is crawled by the crawling automation system, and the review is analyzed through a review analyzer, and the user can check it through the website produced.
