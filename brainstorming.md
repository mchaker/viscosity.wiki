# Goal
Crypto exchange for new/seedling cryptocurrencies that need a place to grow

---

idea sparks:
* real quant firms use FPGAs to trade (must be some reason -- hint: fast)
* cryptos depend on hashing and cpu-intensive ops
* Reconfigure for each coin/algo and round-robin verify transaction queues for currency pairs etc
* small cryptocurrencies need to grow their network to reduce transaction verification time
* Transaction, so e.g. people can get coins into or out of an exchange quicker
* FPGAs can reduce CPU workload and speed up clearing an order book (all trades as signals, stream process -- Funneling orders through a pipeline)
* Or even on the exchange, bulk orders for currency pairs could be accelerated (not on the blockchain, since just local) since the fpga would be like a pipeline
