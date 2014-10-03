### Requirements

* Must be able to start controller instances. ODL support will can come first, but should generalize to multiple controllers.
* Support integration with NB parts of ecosystem, like OpenStack.

* Will need to stand up controller(s). Should generalize to support multiple controllers eventually.
* Should contact Mathieu Lemay about CoreOS Docker work. Would be nice to stand up ODL that way.
* Should support OpenStack integration/perf testing as quickly as possible (real use case).
* Should have library of tests that can be run against any controller. Use IETF proposal as initial set.
* Need stats collection mechanisms. Should generalize to support many devices (servers, vswitches, physical hardware).
* Should be easy to stand up dev env for running the framework. Vagrant and Docker are possibly good options.
* Solid docs
* Solid UT/IT
* Appropriate language choice, Python