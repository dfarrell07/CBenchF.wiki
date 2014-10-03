### Requirements

* Must be able to start controller instances. ODL support will can come first, but should generalize to multiple controllers.
* Must support integration with northbound parts of ecosystem, like OpenStack.
* Must support integration with southbound parts of ecosystem, like Open vSwitch and physical hardware.
* Must have library of performance tests that can be run against controllers. May use [this IETF proposal](http://tools.ietf.org/html/draft-bhuvan-bmwg-of-controller-benchmarking-00) as a starting point.
* Must be able to collect stats from NB/SB devices.
* Must have very good documentation, including docstrings, user guides and a thorough README.
* Must have a solid suite of unit tests, to verify that the code actually works and to lower the barrier of entry for contributors (easy assurance that they didn't break anything).
* Must be easy to stand up a development environment, both for running the framework and contributing. Vagrant and Docker are tools that may make this easier and should be considered.
* Must be written in an appropriate language. Should allow developers to read and understand the codebase quickly, should prevent unnecessary effort (stdlib calls over re-implementation), should allow critical paths to be optimized if necessary. Planning on using Python.
* Should support simulating network complex topologies, and/or allocating actual topologies.