# Existing Records Project

### Description
The current version of the miner software has been saving tweets to a CouchDB database and Redis server. In order to efficiently deal with the data, the existing records need to be transferred to the project MySQL database. A subset of the records have already been transferred.

### Tasks
* CouchDB record extraction
* Check if record already in MySQL
    * Comparison of storing recorded record ids in Redis vs. MySQL

* Record formatting
    * Optimal table structure
    * Write unit tests for extracting components from extracted record

* MySQL insertion
    * Handles the insertion of the record. Perhaps best done as transaction to ensure all parts of the record are properly written.
* Insertion verification
    * Verify that record stored. If necessary, record id so do not try again to record it.

### File notes