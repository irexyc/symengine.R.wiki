This is a gsoc project aiming to bring more features from Symengine to R platform. In the next three months, I will accomplish the core part of operations and improve usability of Symengine.R. In the end, it will be easy to install and convenient to work with.


Part of coding plan are listed below:
#### stage 1
##### Prior - May 14
* Get familiar with Travis CI and connect to my Github
* Investigate Git command specification and find a proper way to merge, pull request
* Get familiar with AppVeyor

##### May 15 - May 28
* Implement S4 classes for CDenseMatrix, CSparseMatrix
* Implement basic and helper constructor functions
* Add [, [[, [<- support for Matrix class
* Write test code for Matrix class

##### May 29 - June 11
* Implement S4 classed for  CSetBasic, CMapBasicBasic in R&C level
* Implement insert, get, size function for map in C level
* Implement insert, get, size, find, erase function for set in C level
* Wrapper these functions in R level and add generic functions
* Write test case.
* **Submit evaluation.**

##### June 12 - June 25
* Implement low-level arithmetic operations between different
* structures in C level
* Wrapper these functions in R level
* Design generic functions to handle vary conditions.
* Add sufficient test case
...







