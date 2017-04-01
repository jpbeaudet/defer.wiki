# Code re-struturing
### Implementation of a code structure using deferred blocks, strategies (assertion deferred list)

The idea here is so implement a easier usage of deferred logic to help developers write a deferred-promise async type of program smootholy and will very few lines of codes. Bots, semi-intelligent automation, decentralized code management or even browser based machine learning could be designed this way. 

The main inspiration of the library comes from twisted.web framework in python, but javascript and in this case nodejs offer us to the power to mix the promise and deferred together. 

So, the task here is to built a structure of code 'blocks', consisting in chains of deferred(or deferred list) that are linked to custom strategies and can interact together more or less as in object oriented programming. All return value of each step of one particular block is parsed against the promised return value of the particular method being deferred. 

Strategies are a special kind of "blocks" that will chain assertion(against return value) and will route a specific callback, errback or fallback depending on the assertions result. Strategies will be bound on each "blocks" deferred method return value and serve as templates. The library will still support basic anonymous strategy (as it is now) . 

PS: custom javascript method will be implemented as custom assertion very soon. For the moment there is only basic logic (<, >, ==, <=,>=, types, Boolean, regexp). 

