Each benchmark has a few configurable arguments.
To edit the arguments, go to `make_scripts/tests/$test_name.sh` and edit the relevant parameters.<br>
In the following `${i}` describes the i-th argument of the benchmark.
## test_correct
### Description
The benchmark tests the system when all nodes are correct and the system is mostly synchronized while varying with the number of workers. <br>
The server simulates clients by filling each block to its full capacity.
### Arguments
* `${1}` - The initiated number of workers.
* `${2}` - The highest number of workers.
* `${3}` - The number of workers interval. The benchmark runs for every number of workers in the range [${1}, ${2}] with ${3} interval.
* `${4}` - Transaction size
* `${5}` - The initiate Timeout to begin with. We recommend starting with about to 10 times the network latency.
* `${6}` - Block size (in Transactions/Block).
* `${7}` - The benchmark test. Each workers configuration will be run for `${7}` seconds.
## test_benign_failures
### Description
The benchmark tests the system with _f_ benign failures. A benign failure means that a node is crashing at the beginning of its run and as a result does not participate in the protocol.
### Arguments
* `${1}` - The initiated number of workers.
* `${2}` - The highest number of workers.
* `${3}` - The number of workers interval. The benchmark runs for every number of workers in the range [${1}, ${2}] with ${3} interval.
* `${4}` - Transaction size
* `${5}` - The initiate Timeout to begin with. We recommend starting with about to 10 times the network latency.
* `${6}` - Block size (in Transactions/Block).
* `${7}` - The benchmark test. Each workers configuration will be run for `${7}` seconds.
* `${8}` - The time that the faulty nodes will run before crashing.
## test_async
### Description
The benchmark tests the system in an asynchronous period. When a node is asynchronous it delays in a bounded arbitrary time in each round of the algorithm.<br>
The server simulates clients by filling each block to its full capacity.
### Arguments
* `${1}` - The initiated number of workers.
* `${2}` - The highest number of workers.
* `${3}` - The number of workers interval. The benchmark runs for every number of workers in the range [${1}, ${2}] with ${3} interval.
* `${4}` - Transaction size
* `${5}` - The initiate Timeout to begin with. We recommend starting with about to 10 times the network latency.
* `${6}` - Block size (in Transactions/Block).
* `${7}` - The benchmark test. Each workers configuration will be run for `${7}` seconds.
* `${8}` - A bound on the delay time of a node.
## test_byz_failures
### Description
The benchmark tests the system when _f_ nodes are behaving Byzantly. A Byzantine node behaves arbitrarily w.r.t. the algorithm (including, sending different messages than expected, arbitrarily delays and crashing).<br>
The server simulates clients by filling each block to its full capacity.
### Arguments
* `${1}` - The initiated number of workers.
* `${2}` - The highest number of workers.
* `${3}` - The number of workers interval. The benchmark runs for every number of workers in the range [${1}, ${2}] with ${3} interval.
* `${4}` - Transaction size
* `${5}` - The initiate Timeout to begin with. We recommend starting with about to 10 times the network latency.
* `${6}` - Block size (in Transactions/Block).
* `${7}` - The benchmark test. Each workers configuration will be run for `${7}` seconds.
* `${8}` - A bound on the delay time of a node. A Byzantine node may behave asynchronously at any point, including during the recovery procedure.
## test_correct_with_clients
### Description
The benchmark tests the system when _n_ clients are sending up to 100 write requests each.
It summarizes the delays from the clients' point of view as well as the nodes statistics.
### Arguments
* `${1}` - The initiated number of workers.
* `${2}` - The highest number of workers.
* `${3}` - The number of workers interval. The benchmark runs for every number of workers in the range [${1}, ${2}] with ${3} interval.
* `${4}` - Transaction size
* `${5}` - The initiate Timeout to begin with. We recommend starting with about to 10 times the network latency.
* `${6}` - Block size (in Transactions/Block).
* `${7}` - The benchmark test. Each workers configuration will be run for `${7}` seconds. Note that this argument affects only the nodes time. A client will terminate only it has successfully added 100 write requests to the system.