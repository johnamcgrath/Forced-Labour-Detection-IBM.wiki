## CSV format:

title, ad_id, desc, city, country


## Scrapy

Packages:  
```
pip install scrapy
```  
Creating a Scrapy project:  
```
scrapy startproject projectname
```
Creating a spider:
```
cd projectname/projectname/spiders/
scrapy genspider spidername www.example.com
```
Running a spider:
```
scrapy crawl spidername
```
Extraction logic goes under the `parse()` function in spidername.py  
Settings (e.g. feed/output type, user agent, etc.) go in settings.py  

Note: when outputting to a file, written data is persistent between runs with -o argument and overwrites any existing file with -O argument. Beware of duplicated data.

[How to pass a user defined argument in scrapy spider](https://stackoverflow.com/a/41123138)

[Scrapy Tutorial — Scrapy 2.5.1 documentation](https://doc.scrapy.org/en/latest/intro/tutorial.html)  
[Web Scraping in Python using Scrapy (with multiple examples)](https://www.analyticsvidhya.com/blog/2017/07/web-scraping-in-python-using-scrapy/)  
[Easy web scraping with Scrapy | ScrapingBee](https://www.scrapingbee.com/blog/web-scraping-with-scrapy/)  
[Scraping The Steam Game Store With Scrapy](https://www.zyte.com/blog/scraping-the-steam-game-store-with-scrapy/)  
[Scrapy Docs](https://docs.scrapy.org/en/latest/)  
[Scrapy spider crawling](https://doc.scrapy.org/en/latest/topics/spiders.html#crawlspider)  
[Scrapy link extractors](https://doc.scrapy.org/en/latest/topics/link-extractors.html#topics-link-extractors)  


## Beautiful Soup example

Packages:
```
pip install requests
pip install bs4
```
You may run this example as a Python script (bs-eg-scrape.py) or as a Jupyter Notebook (bs-eg-scrape.ipynb)
