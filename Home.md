<img width="67" src="https://github.com/jenglezou/pasilla/blob/master/documentation/ImagesForWiki/flame-clipart-red-flame-hi.png"/> Pasilla is a framework that allows a tester to create Protractor tests without writing any JavaScript code.  The tester uses familiar tools to simply assemble a sequence of keywords and data into a test script.  Excel is used to create the test script and is also used to maintain a centralised store of test data.  Pasilla provides utilities to automatically convert the Excel test script and data into pure JavaScript Protractor code.  This means that the tests can be run using any tool that supports Protractor like WebStorm IDE, Grunt and TeamCity.  So, Pasilla takes the pain out of developing Protractor tests without losing the benefits of the Jasmine BDD format and the integration with other tools.

It all sounds a little too good to be true and, in a way, it is.  The JavaScript Protractor code underpinning each keyword still has to be handcrafted.  Pasilla helps with this by standardising the way in which the keyword program code is written - how it is called, how it handles data passed to it, and how it can be reused and combined with other keywords.

# Overview
The diagram below shows the "traditional" organisation of a Protractor test. It involves a protractor config file (eg "protractorConfig.js") and one or more specification files that end with ".pro.js".  These files contain JavaScript code.   The specification file, "myTest.pro.js" in the example below, is in the Jasmine "describe/it" format.

<img width="500" src="https://github.com/jenglezou/pasilla/blob/master/documentation/ImagesForWiki/ProtractorRunOverview.png"/>

Pasilla is pretty much the same except for the introduction of a script file (ending with ".script.js") and an optional test data file (ending with ".data.js") as shown in the diagram below.  Again, these files are JavaScript code files.  This time the "myTest.pro.js" specification file has a slightly different structure.  It still contains the "describe" but instead of a static sequence of "it" sections it uses a looping mechanism that reads in the "myTest.script.js" file and implements the appropriate set of "it" sections dynamically at run-time.

<img width="500" src="https://github.com/jenglezou/pasilla/blob/master/documentation/ImagesForWiki/PasillaRunOverviewGrey.png"/>

````Javascript
describe('Example test scenario', function () {

// ---------------------------------------------------
// ---------------------------------------------------
    it("Start", function () {

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

// ---------------------------------------------------
// ---------------------------------------------------
    it("Signin", function () {
        var username='testuser1';
		var password='3X4mpl3';

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

// ---------------------------------------------------
// ---------------------------------------------------
    it("DoSomething A", function () {
        var dataItem1='DataItem';

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

// ---------------------------------------------------
// ---------------------------------------------------
    it("DoSomething B", function () {
        var dataItem1='DataItem';

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

// ---------------------------------------------------
// ---------------------------------------------------
    it("DoSomething C", function () {
        var dataItem1='DataItem';

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

// ---------------------------------------------------
// ---------------------------------------------------
    it("DoSomething D", function () {
        var dataItem1='DataItem';

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

// ---------------------------------------------------
// ---------------------------------------------------
    it("DoSomething E", function () {
        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

	// ---------------------------------------------------
// ---------------------------------------------------
    it("Signout", function () {

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);
	
// ---------------------------------------------------
// ---------------------------------------------------
    it("End", function () {

        // code for functionality goes here
        // can use expect().toEqual() for assertions
    },120000);

}, 60000);
````

````java
describe('Example test scenario', function () {				// ---------------------------------------------------
                                                            // ---------------------------------------------------
// ---------------------------------------------------          it("DoSomething C", function () {
// ---------------------------------------------------              var dataItem1='DataItem';
    it("Start", function () {                               
                                                                    // code for functionality goes here
        // code for functionality goes here                         // can use expect().toEqual() for assertions
        // can use expect().toEqual() for assertions            },120000);
    },120000);                                              
                                                            // ---------------------------------------------------
// ---------------------------------------------------      // ---------------------------------------------------
// ---------------------------------------------------          it("DoSomething D", function () {
    it("Signin", function () {                                      var dataItem1='DataItem';
        var username='testuser1';                           
		var password='3X4mpl3';                                     // code for functionality goes here
                                                                    // can use expect().toEqual() for assertions
        // code for functionality goes here                     },120000);
        // can use expect().toEqual() for assertions        
    },120000);                                              // ---------------------------------------------------
                                                            // ---------------------------------------------------
// ---------------------------------------------------          it("DoSomething E", function () {
// ---------------------------------------------------              // code for functionality goes here
    it("DoSomething A", function () {                               // can use expect().toEqual() for assertions
        var dataItem1='DataItem';                               },120000);
                                                            
        // code for functionality goes here                 	// ---------------------------------------------------
        // can use expect().toEqual() for assertions        // ---------------------------------------------------
    },120000);                                                  it("Signout", function () {
                                                            
// ---------------------------------------------------              // code for functionality goes here
// ---------------------------------------------------              // can use expect().toEqual() for assertions
    it("DoSomething B", function () {                           },120000);
        var dataItem1='DataItem';                           	
                                                            // ---------------------------------------------------
        // code for functionality goes here                 // ---------------------------------------------------
        // can use expect().toEqual() for assertions            it("End", function () {
    },120000);                                              
                                                                    // code for functionality goes here
                                                                    // can use expect().toEqual() for assertions
                                                                },120000);
                                                            
                                                            }, 60000);
````