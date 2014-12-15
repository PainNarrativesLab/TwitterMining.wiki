This page documents the repository file structure (i.e., what belongs where)

Active projects files are in the main repository directory.

## Folders
The following are the only folders in the repository.

### tests
* Contains unit tests for all code in this repository. 
* Files should be named so that the tests can be automatically run with nose 
* Everything new in a pull request must have corresponding unit tests. Any modifications of existing code should pass the existing unit tests.

### cover
* Automatically generated .html files illustrating code coverage on most recent build. 
* These may be of interest to those writing unit tests or refactoring existing code.

### deprecated
* Old, no longer used files. 
* These are here solely for reference. They normally should be ignored.  