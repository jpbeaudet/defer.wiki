# Welcome to defer.js documentation section:
###### Author: Jean-Philippe Beaudet@S3R3NITY Technologies
###### Version: 0.0.1
###### License: 
The MIT License (MIT)
Copyright (c) 2017 Jean-Philippe Beaudet

###### Description: 
Defer.js is a async implementation of twisted.web python type of logic. It add the concept of fallback on promise and condition of success and rejection including all logical operator. With the addition of deferred routines, it become now possible to create full automated, reactive javascript very easily in a very literate way. (inspired from python). 

It is currently the goal to refactor it to become a usable lightweight framework for full automation. 
###### It will include:
* Chained callbacks (each output value returned to the next callback)
* Parallel callbacks ( deferredlist)
* Nested chained and parallel callbacks
* Promise with logical operator condition for success and rejection
* Deferred routines that will include one or more deferred object and/or promises that will fire dynamically depending on their input/output
* Possibility of including source namespace for args/variables to be fetched on callback, fallback or any condition, permitting to fetch new data on the fly. (Full automation)
* template types for code blocks, promise assertion code blocks and all sort of prototypes to handle smart routing and for easier structuring of the code with very few lines of codes. 
* decorators for easier declaration of a blocks type
* event driven implementation with event blocks and triggers, injectors and emitters that will implement the full deferred/promise routing logic.
* will accept custom js methods and regexp and code blocks (strategies) as promise condition. 
* it will be optimized via prototypes, multi-threads, and generator/iterators usages

## Installation: (for the moment)
###### or (In the mean time):
clone the repo and require index.js:

````
    var defer = require('pathto/index.js')
````

(browser side usage will be implemented via a worker file that will need to be initiated (( mainly to try and adapt to angular type of programming)) )

## Usage:
###### Chained callbacks (deferred object)
###### Parallel callbacks (deferred lists)  
###### Promises and fallbacks (promises)
###### Promise logical operator
###### Deferred routines (deferred routines)
###### Nesting callbacks, promises
###### Nesting callbacks, promises and deferred routines
###### Adding source for routines to fetch their data on the promises results

## Structure:
The structure allows a a way to use code blocks and promise assertion in a templating way, using decorators and prototypes.
###### "Blocks" : 
Code blocks with a namespace declared once and built as a protoype
###### "event-blocks" : 
Special kind of code blocks that will use a switch case for event handling. (the switch is basically an array of case that will be built on the fly and can be modified ) it will be possible to push or remove events from case list on the fly refering to the orrect template prototypes.
###### "strategies" : 
Special kind of blocks that must absolutly return a final value as a boolean. It is declared the same way as blocks and can chain multiple deferred and use itself external strategies blocks or code blocks or event-blocks
###### "injectors" : special code blocks that will bind data streams from :
###### "emitters" : 
###### "meta-class" : 
###### "class" : 
###### "global strategy" : 

## Example:
The main goal of defer.js is to make heavy asynchronous JavaScript easy and allow full automation with very little number of lines of code. It has also the goal to permit fully decentralized automation(even AI) with JavaScript. 
###### long async script with callback implementation vs defer
###### automated bot with defer
###### recursive automation with defer
###### nesting multiple deferred routines for decentralized automation