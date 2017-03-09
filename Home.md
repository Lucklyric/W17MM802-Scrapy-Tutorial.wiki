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

###Extract CS_Staff Data to Json

```python
import scrapy


class CsSpider_ex2(scrapy.Spider):
    name = "cs_ex2"

    def start_requests(self):
        urls = [
            "https://www.ualberta.ca/computing-science/faculty-and-staff/faculty",
        ]
        for url in urls:
            yield scrapy.Request(url=url, callback=self.parse)

    def parse(self, response):
        for person in response.xpath('//tbody/tr'):
            person_item = {}
            rows = person.xpath('./td')
            first_row = rows[0].xpath('./a/text()').extract()
            person_item['name'] = first_row[0]
            person_item['position'] = first_row[1]
            person_item['department'] = rows[
                1].xpath('./text()').extract_first()
            area = rows[2].xpath('./text()').extract_first()
            person_item['area'] = area if area is not None else "N/A"
            phone = rows[3].xpath('./text()').extract_first()
            person_item['phone'] = phone if phone is not None else "N/A"
            person_item['email'] = rows[3].xpath('./a/text()').extract_first()
            yield person_item
```
Using CLI to output to JSON file
```
$ scrapy crawl cs_ex2 -o cs_staff.json # output to json file 
```

###Spider-Item-Pipeline structure
Define the item for cs_staff in items.py
```python
import scrapy

class CSStaff(scrapy.Item):
    name = scrapy.Field()
    position = scrapy.Field()
    department = scrapy.Field()
    area= scrapy.Field()
    phone= scrapy.Field()
    email= scrapy.Field()
```

Define the pipeline in pipelines.py
```python
from scrapy import log
import json
class CSStaffPipelineEx3(object):
    def __init__(self):
        log.msg('CSStaffPipelineEx3 Init')

    def open_spider(self, spider):
        self.file = open('cs_staff_ex3.json','wb')

    def close_spider(self,spider):
        log.msg('clos spider')
        self.file.close()

    def process_item(self,item,spider):
        line = json.dumps(dict(item)) + "\n"
        self.file.write(line)
        log.msg("add"+item,level=log.DEBUG,spider=spider)
        return item

```
Enable pipelines in setting.py
```python
ITEM_PIPELINES = {
   'tutorial.pipelines.CSStaffPipelineKijijiMongo': 100,#integer values is the determin the order in which they run from lower to higher
}

```
## Introduction of MongDB
Install MongoDB: [Link](https://docs.mongodb.com/master/tutorial/install-mongodb-on-ubuntu/?_ga=1.122977166.423304127.1488867109)

create a default db directory 
```
$ sudo mkdir /data/db
```

Start the MongoDB
```
sudo mongod --rest # --rest with html interface
```

CLI mongo Client
```
$ mongo
```

GUI mongoDB client:[robomongo](https://robomongo.org/)

Install pymongo
```
$ pip install pymongo
```


## Kijiji Example