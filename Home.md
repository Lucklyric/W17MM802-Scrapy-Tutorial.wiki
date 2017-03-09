#Scrpay Tutorial W17MM802
## Table of Contents
 * [Background](#background)
 * [Introudction of Scrapy](#introduction-of-scrapy)
 * [Computing Science Faculty Example](#computing-science-faculty-example)
 * [Introduction of MongDB](#introduction-of-mongdb)
 * [Kijiji Example](#kijiji-example)

![alt text](https://github.com/Lucklyric/W17MM802-Scrapy-Tutorial/blob/master/Notes/images/scrapy.png)
## Objective
 The World Wide Web is a vast resources of Multimedia contents in varied formats. Crawling useful web pages and scraping the pages to trasform unstructured data to structured data (especially for multimeda content) into database become important and usefull. The extracted multimedia data could be used for further post processing and analysis. It can be treated as an early stage work to accelerate and benefits the Multimedia Data Mining Research, its outcome could be used for most of Multimedia Data Mining Project.

 **Web Crawling**: Crawl to the deepest and widest of the webpages.

 **Web Scraper**: Involves extrating and retrieving information from web.
 
## Introduction of Scrapy 
[Scrapy:](https://scrapy.org/)
 * "Scrapy is an application framework for crawling web sites and extracting structured data which can be used for a wide range of useful applications, like data mining, information processing or historical archival" 
 * [Twisted:](http://twistedmatrix.com/trac/) Python networking engine
 * [lxml:](http://lxml.de/) Python XML + HTML parser

###Installation
1. [Virtualenv](https://virtualenv.pypa.io/en/stable/installation/)

 ```
 $ [sudo] pip install virtualenv # install the virtualenv
 ``` 

 ```
 $ virtualenv --no-site-packages [name e.g tutorial] # create virtualenv with completely separate and isolated Python environment
 ``` 

 ```
 $ source [virtualen name e.g tutorial]/bin/activate # activate the virtualenv
 ``` 

 ```
 (tutorial) $ deactivate # deactivate the virtualenv
 ``` 

2. [Scrapy](https://scrapy.readthedocs.io/en/latest/intro/install.html#installing-scrapy)
 ```
 $ pip install Scrapy
 ``` 

## Computing Science Faculty Example
###Creating a project
```
$ scrapy startproject [name e.g. tutorial]
```
The project content should have following contents:
```
tutorial/
    scrapy.cfg            # deploy configuration file

    tutorial/             # project's Python module, you'll import your code from here
        __init__.py

        items.py          # project items definition file

        pipelines.py      # project pipelines file

        settings.py       # project settings file

        spiders/          # a directory where you'll later put your spiders
            __init__.py
```

###First Spider for downloading a html page
```python
import scrapy

class CsSpider_ex1(scrapy.Spider):
    name = "cs_ex1"

    def start_requests(self):
        urls = [
            "https://www.ualberta.ca/computing-science/faculty-and-staff/faculty",
        ]
        for url in urls:
            yield scrapy.Request(url=url, callback=self.parse)

    def parse(self, response):
        filename = "cs_faculty_Members_ex1.html"
        with open(filename,'wb') as f:
            f.write(response.body)
        self.log('Saved file %s' % filename)
```

###Run Spider
Go to the project's top level directory and run:
```
$ scrapy crawl [spider_name e.g. cs_ex1] 
```

###Extract Data
Using Scrapy shell for testing
```
$ scrapy shell [localfile or remote website e.g. ./cs_faculty_Members_ex1.html or https://www.ualberta.ca/computing-science/faculty-and-staff/faculty] 
```
Xpath: Scrapy selector [cheatsheet](http://ricostacruz.com/cheatsheets/xpath.html)
e.g
```
response.xpath(‘//tbody/tr’)[0].xpath(‘./td’)[0].xpath(‘./a/text()’)[0]
```
## Introduction of MongDB

## Kijiji Example