#TwitterMining project
***

## Project purpose
This project develops the machinery for mining pain-related tweets from Twitter and then processing and storing the results in various databases. It also handles the back-end for storing the results of the data analysis project. 

This repository does not deal with the analysis of the material mined from Twitter (that is the purview of PainNarrativesLab/TwitterDataAnalysis).  

## Student involvement
### Technologies (programming)
Students involved in this portion of the project will be using the following languages/technologies:
* Python
* MySQL databases
* Redis key-value servers
* CouchDB NoSQL databases

### Non-programming roles
Don't want to learn programming? You can still be involved! 
* Literature reviewers: We need people to find relevant scholarly articles and add to our wiki.
* Analysis discussants: Everyone is welcome to participate in discussions of results at all levels    


## Project components
The following are brief descriptions of the subprojects with links to the subproject pages.

### Recording existing records from CouchDB to MySQL
The current version of the miner software has been saving tweets to a CouchDB database and Redis server. In order to efficiently deal with the data, the existing records need to be transferred to the project MySQL database. A subset of the records have already been transferred.

[Subproject page link](ExistingRecordsProject) 

### Setting up miner to save directly to MySQL
The amount of records has grown beyond the useful capacities of the CouchDB database. It will be better to have the miner software directly save new tweets to MySQL. 

The current plan is to introduce a (pythonic) adaptation of the observer pattern to the miner app. This observer will watch for new tweets to be available and then call separate modules which handle saving the tweets to the various databases. 

This observer will need to be flexible so that as we develop other processes to store graphs in MySQL, those processes can also be called to update the graphs our data analysis project will be using.  

[Subproject page link](MinerObserverProject) 

### Storing graphs in MySQL
Presently, the various graphs that we have been developing out of mined tweets are stored in flat files (mainly .gexf). Our dataset is now large enough that this is no longer efficient. We are looking into storing  graphs in our MySQL database to use its indexing capabilities to give us more flexibility. 

This project involves creating the back-end database structures and storage routines that the data analysis project will use. 

[Subproject page link](GraphStorageProject) 