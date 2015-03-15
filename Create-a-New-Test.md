* Create an Excel test spreadsheet (in [tests/](https://github.com/jenglezou/pasilla/tree/master/tests))
* Generate the .pro.js and .script.js files (run [utilities/GenerateScriptnProJS.hta](https://github.com/jenglezou/pasilla/blob/master/utilities))

![Excel2GenerateScriptnPro.png](https://github.com/jenglezou/pasilla/blob/master/documentation/ImagesForWiki/Excel2GenerateScriptnPro.png)

* Add the test data into the test data Excel spreadsheet ([data/TestData.xlsm](https://github.com/jenglezou/pasilla/tree/master/data))
* Generate the .data.js files (click Generate in Control sheet of data/TestData.xlsm)
* Add the command line to run the tests into a new/existing .bat file
* Add (commit and push) the new files to Git Hub
* Add the .bat file to a TeamCity build configuration
* Run the tests (build configuration) from TeamCity (it will get the changes from Git Hub and run the build configuration)
* Check the test run results (defaults to /temp/AutomatedTestResults/ but this can be changed in [protractorConfig](https://github.com/jenglezou/pasilla/blob/master/protractorConfig.js))