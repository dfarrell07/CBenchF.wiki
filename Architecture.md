## Unstructured thoughts

* Everything will need to be modular.
* Will need to present some kind of standard API for standing up a controller.
* If we have a library of tests, they would need a standard API to run against. I guess this would be an API for the controller.
* Might need an abstraction for each controller, expose an API for tests to call.
* Might want to have the ability to wrap existing tests, expose them as if they are native tests written in this framework.
* Can support multiple ways of standing up controllers, would be exposed via same controller abstraction.
* Should tests make use of a Python testing framework? By tests, I mean perf tests, not UT/IT of framework. They would get setUp and tearDown for free. Pass/fail notions don't make much sense though.
* Need to standardize how results are reported by tests.
* Need to be able to run stats against results.
* May want to be able to do fancy things with results/stats, like building complex reports or publishing them to some well-known site.
* May want to setup some infrastructure to run tests based on builds (weekly, daily, commits), do stats and report results. Similar to what we're doing in Jenkins, but less limited. Jenkins is pretty hard to work within if we want to get fancy.
* It's starting to seem like devices, which I had been thinking of as NB and SB devices like OVS and OpenStack, aren't very different from controllers with regard to the architecture. May want `devices.controllers.*`, `devices.SB.*` and `devices.SB.*`. This should become more clear as I learn more about what we need from non-controller devices.
* Could also just have controllers, NBs and SBs. Throw out the term/idea device. I like this for a number of reasons, including it seeming very silly to call OpenStack a device. I don't know of things we would need to talk to that don't fall into one of those three categories.
* Controller, NB and SB abstractions could also be called plugins (s/abstraction/plugin).
* Need support for simulating complex topologies, and/or allocating topologies.
* Should contact Mathieu Lemay about CoreOS/Docker version of ODL. Standing up controllers that way would be very nice.

## Abstractions
* Controllers
* Perf tests
* Soutbounds
* Northbounds
* Results

### Controller abstractions
* Know how to start the controller
* Know how to configure the controller
* Provide an API for the tests to interact with the controller
* Know how to get controller stats
* Know how to stop controller

### Perf test abstractions
* Know how to do a test
* consume controllers, use their API to do the test
* Output result abstractions
* Consume device abstractions if they need to interact with non-controller devices

### NBs and SBs
* Know how to interact with a NB/SB. For example, pull stats off a box/OpenStack, change the config of a box/OpenStack, 
* Consumed by perf tests

### Results abstractions
* Produced by perf tests
* Consumed by stats and reporting tools

### Other chunks of code that I don't want to call abstractions
* Stats/graphing
* Reporting (some nice format to some usable place)