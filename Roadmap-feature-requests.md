Describe features you would want to see in Voldemort (along with a short description)

* Voldemort multitenancy (store level) - Something as simple as throwing exceptions when a particular store exceeds its pre-determined throughput.
* Memcache protocol support - integrate jmemcached
* [[Duplex request support|http://github.com/kirktrue/voldemort/wiki/Duplex-Request-Response-Communication]] - Support for duplexing the requests to minimize the impact of network latency across data centers
* REST API
* Publishing Client JAR in central Maven repositories -- *not* switching to Maven for the build system :)