## CSV format:

title, ad_id, desc, city, country, date, sector


## Scrapy

Packages:  
```bash
pip install scrapy
```
Creating a Scrapy project:  
```bash
scrapy startproject projectname
```
Creating a spider:
```bash
cd projectname/projectname/spiders/
scrapy genspider spidername www.example.com
```
Running a spider:
```bash
scrapy crawl spidername -O filename.csv
```
Our scrapy project is called `scrapy_eg`, and the spider is called `locanto` so for for this specifically, use:
```bash
cd Web\ Scraper/scrapy_eg/scrapy_eg/spiders
scrapy crawl locanto -O filename.csv
```

Extraction logic goes under the `parse()` function in spidername.py  
Settings (e.g. feed/output type, user agent, etc.) go in settings.py  

Note: when outputting to a file, written data is persistent between runs with -o (lowercase o) argument and overwrites any existing file with -O (uppercase O) argument. Beware of accidentally duplicated or overwritten data.

[How to pass a user defined argument in scrapy spider](https://stackoverflow.com/a/41123138)

[Scrapy Tutorial — Scrapy 2.5.1 documentation](https://doc.scrapy.org/en/latest/intro/tutorial.html)  
[Web Scraping in Python using Scrapy (with multiple examples)](https://www.analyticsvidhya.com/blog/2017/07/web-scraping-in-python-using-scrapy/)  
[Easy web scraping with Scrapy | ScrapingBee](https://www.scrapingbee.com/blog/web-scraping-with-scrapy/)  
[Scraping The Steam Game Store With Scrapy](https://www.zyte.com/blog/scraping-the-steam-game-store-with-scrapy/)  
[Scrapy Docs](https://docs.scrapy.org/en/latest/)  
[Scrapy spider crawling](https://doc.scrapy.org/en/latest/topics/spiders.html#crawlspider)  
[Scrapy link extractors](https://doc.scrapy.org/en/latest/topics/link-extractors.html#topics-link-extractors)  


## Beautiful Soup mini-example

Packages:
```bash
pip install requests
pip install bs4
```
You may run this example as a Python script (bs-eg-scrape.py) or as a Jupyter Notebook (bs-eg-scrape.ipynb)
