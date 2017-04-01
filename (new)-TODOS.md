## Prparation for making it a framework

# TODOS:

### Feature backlog: 

***
###### V 0.0.1
* (PRIME) Add the custom js method as promise. the cutom method emust return a boolean and optionally a return value.  
* (PRIME) Make a ReturnValue.done(<do something here>),deferred_lists_returnValue.done(<do something here>) value on end of final result( last callback or all callback resolved) to run a  final set of strategies that will route a new code blocks at the end of a final action via callback,fallback,errback logic.
* (PRIME) Ensure that return value (if provided) is returned at the .done() for usage of final return value. 
* (PRIME) Make the addCallback,addFallback and addErrback to return its own deferred object for piling( d,addCallback().addErrback ect..) for easier use. 
* (PRIME) Add "strategies" as a template for a set of assertion (basic, custom js method) that can be declared as code "blocks" and even refer to "blocks" for data handling via the custom js methods implementation. 
* (PRIME) Integrate "event-blocks" and "triggers" and the logic to bing a set of "event-blocks" to trigger via an input value. "event-blocks" are declared the same way as normal "blocks" and their return value is parsed via its own declareed set of "strategies" are bound to a data input. Event will then react to triggers and run their according set of blocks that will themselves routes themselves using the strategies on return value of each step of the way. 
* (FEATURE) Add .catch for better error handling that will use currrent valid errback or default (or GLOBAL) errback strategy and run the according "blocks". 
* (FEATURE) Add .then method as the near equivalent of .done() that will accept meta-class, class and custom blocks or custom js methods as parameters and will run it. 
* (PRIME) Add a iterator/generator logic to allow the usage of yield inside of code blocks (will act as a .next() at resolution of a code "blocks" and will parse the current return value normally) and use the yield inside the resolution methods. Finally change the resolution queue object in a generator for optimization. 
(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators)
* (EVAL) Add a decorator logic to wrap : meta-class, class, blocks, event-blocks, triggers, strategies, global-strategy , injectors, emitter; that will save as prototypes for easier use and declaration
* (FEATURE) Add an "injector" blocks as a way for any methods to take args and/or conditions on the fly from any data sources(db queries, push/pull api, endpoints ect..) and bind them the same way as "strategies". They will act on the input value instead of return value. 
* (FEATURE) Add an "emitters" type of blocks that will handle custom event routing that will accept any type of blocks in a switch case. 
###### V 0.1.2

* (FEATURE) add event emitter options for deferred routines
* (FEATURE) add a way for routines and promise to take args and/or conditions on the fly from db or interaction (addPromises.fetchArgs addPromises.fetchSource or something like that)
* (DEV) Make a config.js file 
* (DEV) Add time and elapsed, memory usages time on _verbose for benchmark
* (EVAL) Add timeout delay for function _cb that will fire fallback or errback
* (EVAL) Add test for timeout delay 

###### V 1.0.0

* Publish to npm
* Get peer review from js community and twisted.web python community
* Make a comphreansive documentation in github, npm page and my website

### Add full test for every uses case : 

***

+ Document new example for chain/nesting of callback , promises
+ make an complex example of a recursive program using nested callback, promises. Write a testes and functional version in normal callback approach and one in nested approach

### Done:

***
* ~~base callbacks~~
* ~~Base errbacks~~
* ~~Base promises/fallbacks~~
* ~~Refactor the promises condition to 2 args (operator, value)~~
* ~~Make a new module object function ot handle conditions operators~~
* ~~chain callbacks~~
* ~~parallel callbacks~~
* ~~Promises with conditions~~
+ ~~is equal to(string)~~
+ ~~is not equal~~
+ ~~is in (string)~~
+ ~~is not in (string)~~
+ ~~is equal to (int)~~
+ ~~is not equal to (int)~~
+ ~~is greater than~~
+ ~~is not greater than~~
+ ~~is not lower than~~
+ ~~is lower than~~
+ ~~is type~~
+ ~~is not type~~
+ ~~chain promise conditions args~~
+ ~~chain/nest promises~~
+ ~~routine, nested routine with promises and chain/parallel callback and fallbacks)~~
