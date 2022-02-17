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
Note: when outputting to a file, written data is persistent between runs. So running the same spider twice without deleting the output file will result in duplicated data.  
See [this link](https://www.analyticsvidhya.com/blog/2017/07/web-scraping-in-python-using-scrapy/) for more details.

## Beautiful Soup example

Packages:
```
pip install requests
pip install bs4
```
You may run this example as a Python script (bs-eg-scrape.py) or as a Jupyter Notebook (bs-eg-scrape.ipynb)
