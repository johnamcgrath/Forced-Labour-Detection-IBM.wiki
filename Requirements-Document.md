![Shape4](RackMultipart20220216-4-1pr01kw_html_854c935e172f3c1e.gif)

# **REQUIREMENTS DOCUMENT**

#

## ![Shape1](RackMultipart20220216-4-1pr01kw_html_237499165a11f2b9.gif)

## GROUP 23-Project 12

Ajchan Mamedov - CS Third Year

Robert Jones - CS Second Year

Joseph Hand - CS Second Year

Sheena O&#39;Reilly - CS Second Year

Rían Walter – CS Second Year

Honglin Li - CSB Third Year

Michael Makarenko - CS Third Year

##
## CONTENTS

1.
## Introduction

## **1.1. Overview - Purpose of system**

## **1.2. Scope**

## **1.3. Objectives and success criteria**

## **1.4. Definitions, Abbreviations**

## 2. Current system

## **2.1 Existing Solution**

## **2.2 Competitors**

## 3. Proposed System

## **3.1. Overview**

## **3.2. Functional Requirements**

## **3.3. Non-functional requirements**

## **3.4.** System prototype (models)

## **3.4.1. User interface mockups**

## **3.4.2. Use case model**

## **3.4.3. Object model**

## **3.4.4. Dynamic model**

## **3.4.5 Structural mode**

## **3.5. Architectural Decisions**

## INTRODUCTION

## 1.1. OVERVIEW

Human Trafficking is a multi-billion dollar organised criminal economy; one of the greatest threats to the personal freedoms and human rights of people, especially those from less developed nations, and a challenging law enforcement problem, with a large amount of such activity taking place online. One of IBM&#39;s enterprise social responsibility initiatives is tackling this problem in its many forms; from sex exploitation to forced labour, in collaboration with NGOs and law enforcement agencies internationally.

This project seeks to assist this effort, by making use of IBM&#39;s Watson AI Platform to create a Natural Language Processing (NLP) based model that can help identify the high-risk online job advertisements based on a risk score algorithm that includes factors such as job type, source &amp; destination locations, specific terms &amp; conditions and industry sectors. The output from this model will be used to generate a community network identifying the common identifiers/attributes in the job ads for investigative analysis.

IBM will help/facilitate with the following resources:

• Access to an IBM Watson Studio instance

• Access, selection of publicly available Training datasets

• Project kick-off and mentoring

The aim of the project is to develop a working system of the required NLP model, using websites such as _Locanto_ as a training dataset. A visualisation of the gathered and processed data will also be required.

## 1.2. SCOPE

The project is to be a 3-part working, scalable, system capable of dealing in the range of 5,000-10,000 job ads. The preferred languages/tools are Python, Jupyter Notebooks, and/or Node.js, though others may be used as the project goes on, with client approval.

- The first part consists of gathering job advertisement data from websites hosting job ads, such as Locanto, jobs, indeed, etc.
- The second part is the processing and enrichment of the gathered data.
- The third and final part is the visualisation of indicators in the processed and enriched data.

Job ads, and no other kinds of advertisements, are in scope of this project. For this project specifically, we will be looking at job sites in the English language only. We will not be making use of a database as we will not be storing an overly large amount of data. Instead, we will be storing data in .csv files which can be imported into a database later down the line.

## 1.3. OBJECTIVES AND SUCCESS CRITERIA

The system can be regarded as successful if it meets the requirements given by the client; which is to have a functioning, scalable system.

_ **Objectives:** _

- Collect natural language data from job ad sites
- Store raw the data in a suitable format
- Use a NLP model to assess the collected data for risk factors
- Store the enriched/processed data
- Output the resulting information in an appropriate data visualisation

## 1.4. DEFINITIONS, Abbreviations

**NLP (Natural Language Processing)**- is the computational processing and analysis of natural language data. The goal is a computer capable of &quot;understanding&quot; the contents of documents, including the contextual nuances of the language within them.

**Visualisation** - is the process and/or result of displaying information/data in an aesthetically pleasing and understandable manner, oftentimes in the form of one or several graphs.

**Forced Labour** - is any work relation in which people are employed against their will with the threat of destitution, detention, violence including death, compulsion, or other forms of extreme hardship to either themselves or members of their families.

**API (Application Programming Interface)**- is a connection between computers or between computer programs. It is a type of software interface, offering a service to other pieces of software.

## CURRENT SYSTEM

## 2.1 Existing Solutions

Much research has been conducted on this area, such as this [Entity Resolution approach to isolate instances of Human Trafficking online](https://www.researchgate.net/publication/282181873_An_Entity_Resolution_approach_to_isolate_instances_of_Human_Trafficking_online), and this paper [exploring the characteristics of advertisements targeted at migrant job-seekers](https://www.researchgate.net/publication/338254903_Spotting_the_signs_of_trafficking_recruitment_online_exploring_the_characteristics_of_advertisements_targeted_at_migrant_job-seekers). IBM is currently working on an AI and [blockchain](https://www.independent.co.uk/news/business/news/ford-ibm-blockchain-pilot-prevent-child-labour-democratic-republic-congo-a8731376.html) approach. A previous IBM project worked similarly but for online sex adverts as opposed to job adverts, in order to detect coercion and sex work exploitation.

## 2.2 Competitors

Since this is a non-commercial project aimed primarily at assisting in the fight against criminal activity, there are no competitors in this space.

## PROPOSED SYSTEM

## 3.1. OVERVIEW

The system shall be composed of 3 parts:

1. The system shall gather job advertisement data from job ad websites like Locanto, Indeed and Jobs.ie. This web scraping function should preferably be scalable to any job ad site, and capable of collecting data on at least 5,000 individual job ads.
2. A rule-based NLP model shall be trained to process and enrich the job ad data, scoring ads by risk and mining the high-risk adverts for community indicators, such as location and contact information.
3. A data visualisation of the useful takeaways from the processed data, such as the distribution of locations for high-risk ads.

We will use the following tools:

- Scrapy+Splash for web scraping
- SpaCy for NLP **and maybe** Keras **and/or** Gensim (for additional deep learning and/or topic modelling capabilities respectively)
- py for visualisation graphs
- .csv files for system storage of scraped and enriched data
- Final code in a Jupyter Notebook

## 3.2. FUNCTIONAL REQUIREMENTS

- Web scraping script/function to collect raw job ad data from websites like Locanto.
- NLP rule-based model to process/enrich gathered data.
- Data visualization to display information from the processed data in a useful manner.
- CSV data storage.
- Application Programming Interface (API) at web scraper and NLP model components.

## 3.3. NON-FUNCTIONAL REQUIREMENTS

- User friendly, clear, visualisation
- Appropriate handling of raw and processed data
- Maintainable and well-documented code
- Scalable to any job ad website and high amount of data

## SYSTEM PROTOTYPES

## 3.4.1. USER INTERFACE MOCKUPS

Draft data visualisation mockup ![](RackMultipart20220216-4-1pr01kw_html_61e4eba8dde497d2.png)

Connected dots on map would show source and destination locations of particularly high-risk job adverts. A bar chart or similar graph may display the quantity of ads above a certain risk threshold and another would show the prevalence of certain keywords as risk indicators. A variety of graphs, colour-coded and appealing to the eye, are key.

## 3.4.2. USE CASE MODEL

![](RackMultipart20220216-4-1pr01kw_html_d465f098af2da42b.png)

| **Use Case Name** | Web scraper |
| --- | --- |
| **Actors** | Job advertisement website, System, User |
| **Description** | User inputs target to web scraper function. Scraper gets data from job ad site for a certain number of job ads in some certain category, and forwards the collected raw data to NLP model for enrichment. |
| **Exceptional Path** | Website may be inaccessible to web scraper. |

| **Use Case Name** | NLP model |
| --- | --- |
| **Actors** | System |
| **Description** | Upon receiving data from web scraping function, NLP model processes and enriches the data appropriately, before passing the resulting data to the visualiser. |
| **Exceptional Path** | Data may be corrupted or otherwise rendered unusable before or after enrichment. |

| **Use Case Name** | Visualisation |
| --- | --- |
| **Actors** | System, User |
| **Description** | Processed data is displayed in a series of graphs to allow the user to make sense of the resulting information at a glance and enabling further investigative analysis. |
| **Exceptional Path** | Visualisation may be rendered incorrectly on-screen. Data displayed may be insufficient. |

## 3.4.3. OBJECT MODEL

![](RackMultipart20220216-4-1pr01kw_html_af0f58c9faaca2bc.png)

## 3.4.4. DYNAMIC MODEL

![](RackMultipart20220216-4-1pr01kw_html_fc6cda5440325a56.png)

## 3.4.5 STRUCTURAL MODEL

![](RackMultipart20220216-4-1pr01kw_html_58fd356a08432b71.jpg)

## 3.5 Architectural Decisions

- 3 parts: web scraper, NLP model, Visualisation [client meetings 1 &amp; 2]
- Storage as CSV files (can be imported to a DB later) [client meeting 3]
- API and user interaction/input [client meeting 3]