This is a rough brain dump of possible tests for eventual inclusion in CBenchF's tests lib.

## IETF Draft

The [IETF draft](http://tools.ietf.org/html/draft-bhuvan-bmwg-of-controller-benchmarking-00) I've been talking about for quite some time has been [updated](http://tools.ietf.org/html/draft-bhuvan-bmwg-of-controller-benchmarking-01) (thanks @ Bhuvaneswaran Vengainathan for pinging me about the update).

## Mark Tassinari + Colleagues' Suggestions

These are taken directly out of an email from Mark Tassinari. All credit to him and his colleagues.

### Controller Performance Tests
1.  Single node performance metrics  (repeat test 1,2,3 on OF1.0 switches, OF1.3 switches, unsecured & TLS secured connections)
 1. SB: PktIn Throughput (CBench): Number of packet-ins that can be handled per second by a single controller node.
 1. SB: PktIn Latency (CBench): Average round trip latency between sending flow miss to the controller and getting flow-mod/packet out back from the controller.
 1. SB: PktIn Throughput as a function of number of switches:  Throughput of a controller cluster might decrease as a function of number of switches in the network. Plot of throughput vs. number of switches in the network.
 1. SB: Throughput of Auxiliary channels:Number of PktIn messages that can be handled per second by auxiliary channels. Plot of throughput vs. number of auxiliary channels.  UDP vs TCP?)
 1. SB: How fast can the controller respond to X new simultaneous OF connection requests: 3 scenarios
    * Switches configured with no retries, how many switches get connected
    * Switches configured with retries, how long for X switches to connect
    * Variation to this is to understand this same scenario where “done” is when the controller sends last flow-mod (i.e. to set up hybrid mode)
 1. SB: How much load can controller handle from async events like Flow Removed, Port Status messages or Error messages? 
 1. NB: Determine max rate at which controller can handle various REST calls without drop (for ODL, not sure if this means just getting request into the config datastore or all the way to the switch)
    * Test every API call
    * External apps will have one set of tests with a set of expected results.  Internal apps will have a larger test set with different performance expectations (need some way to measure the rate at which data path notifications can be sent)
    * for ODL – is it necessary to check Operation Data Store, Config data store, RPC notifications
1.  Multi-node Performance (Teaming)
 1. Repeat tests from section 1 from above on a controller cluster:  Expect to see almost linear scaling of the throughput while retaining the latency characteristics of a single node.
 1. Role insertion delay: Time taken for N OpenFlow switches to receive a role request from all connected controllers. Characterization based on number of switches and controllers.
 1. Controller data sync rate: Time taken by controllers to sync data between them (Mark/Sandeep to update)
 1. Controller fail-over latency (unavailability interval): Average duration of time it takes to fail-over from controller master to controller standby node.  I.e.  new leader election complete
1.  Network Service modules:  performance metrics:
 1. Topology convergence time defined as time taken by link manager module to learn all the links in a topology (100 …..50000 links in fully meshed, tree, hub/spoke & leaf/spine)
 1. Shortest path computation: Time taken by topology module to compute of shortest path through a topology (100, 250, 500, and 1000 switches in fully meshed, tree, hub/spoke & leaf/spine topologies)
 1. Node learning rate: Time taken by node manager module to learn X nodes/hosts in a topology.
 1. Path Paving: Known, stable topology, H1 and H2 are learned but not communicating, measure time from first packet-in to last packet-in from any switch.
 
### Controller Limit Tests
1. Measure max. number of openflow connections (devices)  Repeat for OF1.0, OF1.3 unsecured and  TLS secured.
1. Measure max. number of Auxiliary connections across N switches
1. Measure max. number of inter-switch links
1. Measure max. number of nodes/hosts
1. Measure max. number of ports
1. Measure max. number of flows that can be stored in config and operation data stores