# **Research**

## **Papers**

[(PDF) "Spotting the signs" of trafficking recruitment online: exploring the characteristics of advertisements targeted at migrant job-seekers](https://www.researchgate.net/publication/338254903_Spotting_the_signs_of_trafficking_recruitment_online_exploring_the_characteristics_of_advertisements_targeted_at_migrant_job-seekers)

[(PDF) An Entity Resolution approach to isolate instances of Human Trafficking online](https://www.researchgate.net/publication/282181873_An_Entity_Resolution_approach_to_isolate_instances_of_Human_Trafficking_online)

[(PDF) Identifying human trafficking indicators in the UK online sex market](https://www.researchgate.net/publication/354660332_Identifying_human_trafficking_indicators_in_the_UK_online_sex_market)

## **Learning Resources**

Git Version Control and GitHub Desktop Git Client to get started with Git quickly if you have 0 prior experience: [Getting Started with Git and GitHub Desktop](https://www.codecademy.com/article/what-is-git-and-github-desktop)

Python:

[Python 3 Tutorial - Learn Python in 30 Minutes.](https://www.programiz.com/python-programming/tutorial)

[JetBrains PyCharm: Python IDE](https://www.jetbrains.com/pycharm/)(get pro version free with @tcd.ie JetBrains student account)

[Python Reference Documentation](https://www.w3schools.com/python/python_reference.asp)

Regex (Regular Expressions):

[Quick-Start: Regex Cheat Sheet](https://www.rexegg.com/regex-quickstart.html)

Scrapy & Splash:  
Scrapy syntax note: get() = extract_first() and getall() = extract() 

[Web Scraping in Python using Scrapy (with multiple examples)](https://www.analyticsvidhya.com/blog/2017/07/web-scraping-in-python-using-scrapy/)

[Scraping The Steam Game Store With Scrapy](https://www.zyte.com/blog/scraping-the-steam-game-store-with-scrapy/)

[Scrapy Docs](https://docs.scrapy.org/en/latest/)

[Scrapy spider crawling rules](https://doc.scrapy.org/en/latest/topics/spiders.html#scrapy.spiders.Rule)

[Scrapy link extractors](https://doc.scrapy.org/en/latest/topics/link-extractors.html#topics-link-extractors)

[Handling JavaScript In Scrapy With Splash](https://www.zyte.com/blog/handling-javascript-in-scrapy-with-splash/)

Jupyter Notebook:

[What is a Jupyter Notebook?](https://www.youtube.com/watch?v=q_BzsPxwLOE)

[Project Jupyter | Installing Jupyter](https://jupyter.org/install)

Plotly tutorials:

[Python Plotly tutorial](https://www.geeksforgeeks.org/python-plotly-tutorial/)

[Plot Data From Csv](https://plotly.com/python/plot-data-from-csv/)

SpaCy tutorial:

[spaCy 101: Everything you need to know · spaCy Usage Documentation](https://spacy.io/usage/spacy-101)

## **Web Scraping (Michael & Joe)**

We could use APIs, but there's a different one for each site, and some don't offer REST APIs, so this is impractical for our project. We should use a general purpose web scraper.

Example site to scrape: [Jobs | Locanto™ Job Market Ireland](https://www.locanto.ie/Jobs/J/)

According to the below resources, if we are to build our own web scraper, we would be best off using [Scrapy](https://scrapy.org/) since it's purpose-made for web scraping and is scalable, with the [Splash](https://github.com/scrapy-plugins/scrapy-splash) library for JavaScript website compatibility.
[Top 7 Python Web Scraping Tools For Data Scientists](https://analyticsindiamag.com/top-7-python-web-scraping-tools-for-data-scientists/)

[Choose the Best Python Web Scraping Library for Your Application](https://towardsdatascience.com/choose-the-best-python-web-scraping-library-for-your-application-91a68bc81c4f)

[Top Web Scraping Python Libraries Compared](https://www.zyte.com/learn/what-python-web-scraping-tools-are-available/)

![](https://i.imgur.com/azP5Oh0.png)

A potential alternative is the ParseHub API, but since it's limited to 5 requests per second with a 25/sec queue, it's not scalable nor practical.

## **Natural Language Processing (Ajchan & Honglin)**

Main tool:

- [NLTK](https://www.nltk.org/), [CoreNLP](https://stanfordnlp.github.io/CoreNLP/), and [SpaCy](https://spacy.io/) are NLP libraries. CoreNLP is built on Java with Python compatibility. SpaCy is easiest to work with, being object rather than string based. NLTK is more flexible. SpaCy and CoreNLP perform better than NLTK. CoreNLP only supports 8 languages. The latest SpaCy supports 64+ languages. We will likely use **SpaCy**.


Other useful tools:

- [Keras](https://keras.io/) & [PyTorch](https://pytorch.org/) are Machine Learning APIs, PyTorch is low-level and more mathematical while Keras is more high-level. Keras can work on top of Tensorflow or Theano. **Keras** is more appropriate for us. It can be used with SpaCy
- [Gensim](https://radimrehurek.com/gensim/) is a package primarily for topic modelling. **Gensim** can be used with SpaCy.

## **Visualisation (Sheena & Rían)**

Visualisation tool; Plotly.py:

[GitHub - plotly.py: The interactive graphing library for Python](https://github.com/plotly/plotly.py)

[Plotly Python Graphing Library](https://plotly.com/python/)