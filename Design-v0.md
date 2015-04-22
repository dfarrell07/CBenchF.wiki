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

### Other tools
* Stats/graphing
* Reporting (some nice format to some usable place)
* Stretch: A CLI for accessing functionally directly. For example, to start a controller when debugging or query NB/SB devices. 
* Stretch: Functionally for kicking off tests based on external events. Weekly builds of ODL, for example.
* Stretch: Functionally for simulating complex topologies.

## Unstructured thoughts
* Might want to have the ability to wrap existing tests, expose them as if they are native tests written in this framework.
* Can support multiple ways of standing up controllers, would be exposed via same controller abstraction.
* Should tests make use of a Python testing framework? By tests, I mean perf tests, not UT/IT of framework. They would get setUp and tearDown for free. Pass/fail notions don't make much sense though.
* Controller, NB and SB abstractions could also be called plugins (s/abstraction/plugin).
* Should contact Mathieu Lemay about CoreOS/Docker version of ODL. Standing up controllers that way would be very nice.
