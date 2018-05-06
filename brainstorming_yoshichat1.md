(discussing FPGA acceleration of an exchange)

_For new coins*_

_And I mean Bitcoin verification takes a while_

_So e.g. altcoins with smaller nets_

> Do you mean transaction verification or block creation/chain verification?

_Transaction, so e.g. people can get coins into or out of an exchange quicker_

> Ah I see, you have a valid point
> The hashing algo has a lot to do with the speed

_Or even on the exchange, bulk orders for currency pairs could be accelerated (not on the blockchain, since just local) since the fpga would be like a pipeline_

_Funneling orders through a pipeline_

_IDK algo firms use fpgas for nasdaq etc lol_

```
very interesting
you have a point though
If you can speedup asymmetric signature verification
You significantly lower cpu consumption on exchanges
```

```
I'd also speedup the latency for mining pool nodes
Since the nodes are the ones that pick and choose the transactions in the block
The pool nodes verify and assemble the transactions in a block and then sends the block to the asic miners for mining
Lower latency => miners can have more time to work on the block
```

```
seems like the latency for transaction verification is not that high
Kinda makes sense
a full node will verify each transaction from the very beginning
and build an index for each wallet
If a wallet A wants to send x to b
Yeah the server on the exchange would have the wallet
The node always knows that A has Y amount and its easy to know if X is <= Y
Hmm
The binance exchange went from founded to unicorn in 3months
Wth
```
### Let me pitch you another idea
```
Multi-Altcoin staking node
High-uptime, high-security cluster of low power cpus,  capable of staking multiple coins
Internally, they are either multiple pi’s with separate storage units
With a stripped out OS and a.  middleware that allows for you to install wallets and stake while providing a level of segragation between systems
Its a common problem: user downloads bad wallet
Bad wallet has virus
That steals private keys and other wallets
If the wallet isnt being run in an isolated VM or drive entirely
Theres a chance all of your wallets are compromised
This nifty cluster replaces that with a cost effective and elegant solution
```