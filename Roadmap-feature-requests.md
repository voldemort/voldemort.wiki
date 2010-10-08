Describe features you would want to see in Voldemort (along with a short description)

a) Voldemort multitenancy (store level) - Something as simple as throwing exceptions when a particular store exceeds its pre-determined throughput.
b) Memcache protocol support - integrate jmemcached
c) [[Duplex request support|http://github.com/kirktrue/voldemort/wiki/Duplex-Request-Response-Communication]] - Support for duplexing the requests to minimize the impact of network latency across data centers