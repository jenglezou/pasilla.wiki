Welcome to the parsley wiki!

Parsley is a framework that allows a tester to create Protractor tests without writing any JavaScript code.  The tester uses familiar tools to simply assemble a sequence of keywords and data into a test script.  Excel is used to create the test script and is also used to maintain a centralised store of test data.  Parsley provides utilities to automatically convert the Excel test script and data into pure JavaScript Protractor code.  This means that the tests can be run using any tool that supports Protractor including NodeJS, WebStorm IDE, Grunt and TeamCity.  So, Parsley takes the pain out of developing Protractor tests without losing the benefits of the Jasmine BDD format and the integration with other tools.

It all sounds too good to be true and, in a way, it is.  But, in other ways, it isn't.  The JavaScript Protractor code underpinning each keyword still has to be handcrafted.  Parsley helps with this by standardising the way in which the keyword program code is written, how it is called, how it handles data passed to it, and how it can be reused and combined with other keywords to form a script.  The development of the JavaScript keyword code is normally undertaken by a developer or a technical tester.

***Dependencies***
* Node package ***[keyword](https://www.npmjs.com/package/protractor)*** - npm install protractor -g
* Node package ***[keyword](https://www.npmjs.com/package/keyword)*** - npm install keyword
* Node package ***[async](https://www.npmjs.com/package/async)*** - npm install async
* Node package ***[dictionaryjs](https://www.npmjs.com/package/dictionaryjs)*** - npm install dictionaryjs
* Node package ***[replace](https://www.npmjs.com/package/replace)*** - npm install replace
* Node package ***[jasmine-reporters](https://www.npmjs.com/package/jasmine-reporters)*** - npm install jasmine-reporters
* Node package ***[jasmine-spec-reporter](https://www.npmjs.com/package/jasmine-spec-reporter)*** - npm install jasmine-spec-reporter