# 1. Introduction
The purpose of this project is to develop a web application that allows to users detailed search on medical publications on PubMed. Detailed search means that system gives results semantically clustered publications on search query for users to have more meaningful results instead of just a list of publications which consist searched keywords. Also the system allows users to tag paticular articles via annotation.

# 2. Product Scope
On different article search engines, when you search something it return very big list of articles which contaions that search query. This is not ana effective way to help users' demand on their target. This product provides semantically related search results on medical publications and allow users to annotate on selected articles to help other users to find what they want. 

# 3. Intended Audience
This system designed for people who either experts and non-experts on medical area.

# 4. Glossary
**User:** All register members of the system will be defined as User. A User will have the following properties: username, password, and email.

**Search:** It is an object every user can create

**Article:** It is an object which as a results of collected items end of the search, every user can save, delete, annotate

**Cluster:** It is an object that result after analyzing the search query

**Tag:** It is an object every user create, save and delete on a article

**TagMe:** Is a powerful tool that identifies on-the-fly meaningful substrings (called "spots") in an unstructured text and link each of them to a 
pertinent Wikipedia page in an efficient and effective way.

**Django:** Is a high-level Python Web framework that encourages rapid development and clean, pragmatic design.

**Docker:** Is a set of platform as a service (PaaS) products that use OS-level virtualization to deliver software in packages called containers. 

**Wikidata:** A free and open knowledge base that can be read and edited by both humans and machines.

**SPARQL:** An RDF query language—that is, a semantic query language for databases—able to retrieve and manipulate data stored in Resource Description Framework (RDF) format.

# 5. System Requirements
This section illustrates the functional requirements of the system to be developed in detail.

## 5.1. Functional Requirements
### 5.1.1. Authentication Module
5.1.1.1. A user should be able to register himself/herself to system via providing a valid email address, a username, a password.

5.1.1.2. A registered user should be able to log-in with username or email and password.

5.1.1.3. A logged in user should be able to log-out from system.

### 5.1.2. Search Module
5.1.2.1. A user should be able search his/her keywords.

5.1.2.2. The system should be able return number of articles which consists keywords.

5.1.2.3. The system should be able show concepts which is related to search query.

5.1.2.4. The system should be able show co-occurred words.

5.1.2.5. The system should be able cluster articles semantically based on co-occurred concepts.

5.1.2.6. A user should be able to choose clustered articles.

5.1.2.7. The system should be able show list of chosen articles.

5.1.2.8. A user should be able to select an article amongs list of chosen cluster.

5.1.2.9. A user should be able to save or delete selected article.

### 5.1.3. Tag Module
5.1.3.1. A user should be able to create, save and delete a tag on an article.

5.1.3.2. A user should be able to use media links as tags.

5.1.3.3. A user should be able to view tags on an article.

5.1.3.4. A user should be able to view list of tags on the system.

## 5.2. Non-Functional Requirements

### 5.2.1. Performance
5.2.1.1. The system should have a flexible structure to scale up with the number of reports and users.

5.2.1.2. The system should perform the tasks as fast as possible.

### 5.2.2. Reliability
5.2.2.1. The system should be able to produce what is required.

5.2.2.2. The system should be able to reproduce the same numeric results when it is run on the same with same parameters multiple times.

### 5.2.3. Availability
5.2.3.1. The system should be available to any user any time via a browser.

### 5.2.4. Usability
5.2.4.1. The system should have easy, clean, intuitive, and informative user interface.

5.2.4.2. They system should have smooth user experience.

### 5.2.5. Data Source and Helper
5.2.5.1. The system should use PubMed as data source.

5.2.5.1. The system should use WikiData and TagMe as helper source for processing