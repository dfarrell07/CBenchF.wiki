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

## Abstractions
* Controllers
* Perf tests
* Devices (SB vs NB?)
* Results

### Other chunks of code that I don't want to call abstractions
* Stats/graphing
* Reporting (some nice format to some usable place)