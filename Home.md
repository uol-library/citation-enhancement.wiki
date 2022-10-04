Reading Lists Citation Enhancement
----------------------------------

This software was written to collect country affiliation data on authors of reading list citations. This is an extension of work done by Imperial College, London. [(see ref 1)](#references)

Imperial's work used a single source, the Web of Science API Expanded, and retrieved data using DOIs. In our extension, we also included the sources VIAF (stronger than WoS for books) and Scopus (like WoS, article-focused, but also including some books and other resources). We also searched for resources by author and title where no DOI was available.

Approach in brief
-----------------

For this phase of the project, we are not providing a simple end-user application, nor any website or database, and we are not harvesting data routinely for all reading lists. 

We are providing a set of individual scripts for the various steps in the process, which are run by an operator in IT, against a relatively small set of reading lists. The output data is shared with the Library and Project staff.

The scripts are written in PHP. API interaction is over https with JSON the preferred format (although some APIs only offer XML). JSON is used as the temporary intermediate storage format and UTF-8-encoded CSV as the output format for the Library and Project staff.

The process could be modified or extended: e.g. the WoS integration could be left out if an organisation does not have a subscription to the API; additional integrations with other data sources could be coded in an analagous way to the existing ones; and data could be output in different formats.

Contents
--------

### Installation

* [[1.1 Install, configure and run the software]]
* [[1.2 API keys]]
* [[1.3 The Individual Scripts]]
* [[1.4 The batch script]]
* [[1.5 Error handling]]

### Data Integrations

* [[2.1 Interaction with Alma and Leganto]]
* [[2.2 Searching the data sources]]
* [[2.3 Author title similarity scores]]
* [[2.4 Data structure in citation files]]
* [[2.5 Encoding and special characters]]

### Reports

* [[3.1 Export scripts]]
* [[3.2 Columns in the reports]]
* [[3.3 The short report export script]]
* [[3.4 The long report export script]]
* [[3.5 Re-run export without re-fetching data]]

Using the software
------------------

The software repository is: https://github.com/uol-library/citation-enhancement

Although written for Leeds, this software could be used by other institutions, provided they use Ex Libris’s Alma and Leganto, and have subscriptions to Elsevier's Scopus and the Web of Science and the WoS API Expanded (a WoS subscription alone is not sufficient).

Configuration for different organisations is a question of populating a file config.ini with the organisation's own API keys for the
various data sources.

Possible further development work
---------------------------------

* Obtain additional country information by looking up non-country affiliation data (e.g. "Toronto") in a suitable service (VIAF?) to identify the country (e.g. "Canada")
* Explore other data sources for authors e.g. Wikipedia, Google Scholar
* Improve error handling and reporting
* Store results in a database, and surface data in an interactive website for Library and academic staff

References
----------
1. Price, R., Skopec, M., Mackenzie, S. et al. A novel data solution to inform curriculum
decolonisation: the case of the Imperial College London Masters of Public Health.
Scientometrics 127, 1021–1037 (2022). https://doi.org/10.1007/s11192-021-04231-3
plus supplemental materials: https://osf.io/cyj2x/
2. Country code and name mapping uses data from http://country.io/data/


