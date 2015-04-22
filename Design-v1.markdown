# Design v1

## Better name

* CPerf

## Requirements

### Extensible

Should be modeler, or otherwise architectured for a similar effect, such that there can be multiple providers of a service.

For example, the OF SB test and the ODL NB test are *providers* of a perf test *service*.

As another example, both the ODL abstraction and <some other controller> abstraction are *providers* of an SDN controller under test (CUT? lol) *service*.

#### User story

A company wants to add ODL support for their perf testing tool.

They would simply create a CBenchF test abstraction for their tool and tie it into the rest of CBenchF. The code to stand up ODL, which would already be provided by the ODL Controller abstraction, would avoid duplication

### Scale

Perf tests that need to do a huge amount of work (spam PktIn msgs) will scale horizontally via threading/multiprocessing, not vertically by exceptionally fast code (writing in C, like Rob Sherwood did with CBench).

### CI Integration

CBenchF should trivially integrate into Continuous Integration environments.

For example, if ODL wants to run CBench tests against build artifacts in CI, we should provide an exceptionally easy process for using CBenchF through their Jenkins CI system.

Providing docs on/examples of JJB integration may be a part of this requirement.

It would be cool to run CBenchF against some stable a set of controller/test pairs on a regular basis in a CBenchF-owned CI system.

## Abstractions

### Controllers

#### ODL

Stands up ODL via Puppet mod, maybe punted to another abstraction

#### `<some other controller>`

It would be helpful for a number of reasons (better arch design, test result comparison) to support running perf tests against more than one controller.

### Tests

#### OpenFlow Soutbound perf test

This is basically an OpenFlow Packet-In perf tests, much like CBench.

This is a to-be-built perf tool that will replace CBench.

It will consume the ability to send OpenFlow messages from a TBD lib.

It currently seems likely that, in order to assure adequate quality, the pyOF lib will need to be an additional project

#### ODL NB REST tests

Make calls to ODL's NB REST API as a perf test.

Jan's scripts might work, need to look at them in detail.
