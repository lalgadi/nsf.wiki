#Objective
Goal of this project is to identify all manufacturing industry related grants issued by National Science Foundation (NSF).

#Client
AMT – The Association For Manufacturing Technology represents and promotes U.S.-based manufacturing technology and its members—those who design, build, sell, and service the continuously evolving technology that lies at the heart of manufacturing.

#Problem
NSF has metadata to group it’s grants by Organization, Division and Programs, these divisions and programs often cross one or more industry types. 

##e.g
A program classified as Computer Science, could have topics related to chip manufacturing processes.  
A program classified as biology could have topics related to 3d printing technology and materials.  

Currently, NSF grants do not have meta data to group grants by industry.  AMT being an Association of Manufacturing Technology, is primarily interested reviewing Manufacturing related research grants. This application solves that problem by classifying grants into two buckets, Manufacturing and Other, thus saving a lot of otherwise manual work. 

#Data acquisition
Data for NSF grants is publicly available on their website in xml format by year: https://www.nsf.gov/awardsearch/download.jsp

#Approach to the problem
##Data processing:
###Known Manufacturing data:
Manufacturing research articles and papers and concepts associated with each articles. 

###NSF Data
Gather concepts for each of the NSF grants by running them through a text classification service or calculate TF-IDF.
Apply machine learning techniques and use concepts/keywords from Known Manufacturing Data to classify unknown NSF grant data. 

#Deliverables
Code
Paper
Slide Deck




