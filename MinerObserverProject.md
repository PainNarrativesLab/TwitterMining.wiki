#Purpose
The amount of records has grown beyond the useful capacities of the CouchDB database. It will be better to have the miner software directly save new tweets to MySQL. 

This subproject introduces a (pythonic) adaptation of the observer pattern to the miner app. This observer will watch for new tweets to be available and then call separate modules which handle saving the tweets to the various databases. This observer will need to be flexible so that as we develop other processes to store graphs in MySQL, those processes can also be called to update the graphs our data analysis project will be using.  

#Open tasks