Each benchmark yields several output types.
## Servers Output
The servers yield two types of documents:
### Execution logs
can be found at `/tmp/dtoy/out/$dateAndTime/servers/logs/$i` where `$i` is the server ID.
### Results summary
Summarizes the statistics of all servers. Can be found at `/tmp/dtoy/out/$dateAndTime/servers/summary.csv` and is in the following format:

Field | Description
------|------------
Valid | states if the corresponding blockchain is valid (currently set always to true)
id | The server Id
type |  The server type (`r` for regular, 'a' for async, and `b` for Byzantine)
workers | The number of workers
tmo | The average timeout that was measured while running
actTmo | The average of the actual time the server has to wait for messages
maxTmo | The maximal time the server has waited to receive a message
txSize | Transaction size
txInBlock | The maximal block size
txTotal | The total amount of transactions that were decided during the benchmark
duration | The benchmark duration
tps | The Transactions/Second rate
nob | The number of decided blocks
noeb | The number of empty decided blocks
bps | The Blocks/Second rate
avgTxInBlock | The average block size
opt | The number of optimistic decisions
opRate | The ratio of the optimistic decisions out of all the positive decisions
pos | The number of positive decisions
posRate | The ratio of the positive decisions out of all the decisions
neg | The number of negative decisions
negRate | The ratio of negative decisions out of all the decisions
avgNegTime | The average time that took to recover from a negative decision
syncs | The number of invocations of the recovery procedure
BP2T | The average time that took to a block from the moment it was proposed until it was tentatively decided
BP2D | The average time that took to a block from the moment it was proposed until it was definitely decided
BP2DL | The average time that took to a block from the moment it was proposed until it was delivered
HP2T | The average time that took to a header from the moment it was proposed until it was tentatively decided
HP2D | The average time that took to a header from the moment it was proposed until it was definitely decided
HP2DL | The average time that took to a header from the moment it was proposed until it was delivered
HT2D | The average time that took to a header from the moment it was tentatively decided until it was definitely decided
HD2DL | The average time that took to a header from the moment it was definitely decided until it was delivered
suspected | The number of suspected crashed nodes 

## Clients Output
The servers yield two types of documents:
### Execution logs
can be found at `/tmp/dtoy/out/$dateAndTime/clients/logs/$i` where `$i` is the client ID.
### Results summary
Summarizes the statistics of all servers. Can be found at `/tmp/dtoy/out/$dateAndTime/clients/summary.csv` and is in the following format:

Field | Description
------|------------
w | The number of workers
beta | The block size
cid | client Id
txSize | Transaction size
duration | The benchmark time
txNum | The number of transactions each client has written
avgLatency | The average latency of writes from the client point of view
maxLatency | The maximal latency of a write from the client point of view
### Transactions
Summarizes the write requests for each client. Can be found at `/tmp/dtoy/out/$dateAndTime/clients/transactions.csv` and is in the following format:

Field | Description
------|------------
n | Serial number
w | The number of workers
beta | The block size
cid | client Id
txID | Transaction Id
txSize | Transaction size
duration | The benchmark time
txLatency | The latency of a write from the client point of view