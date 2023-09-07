### Problem
We need to expire the queries per client to prevent to tracking all dataset , bloating the memory and performance issues that might arise with continues usage. 

## Current Implementation
We are tracking per query (key) to mapping a set of clients. And because Redis doesn't provide any mechanism (and not planning to do ever) expire elements in set we can't expire clients one by one.

## Proposal
* Instead of holding query - client mapping with `key -> {set}` we can do this : `query:client_name -> value` as key/value pair . right now we don't need to set a value since we only use it as Boolean flag. In this was memory usage will increase but it will not be be high as we don't have any values and identifier (key) is pretty small. 
When the query is expired for a client (queries will expire per client) we also need to check which keys should not be tracked anymore. In other words we need to delete the values from  `key -> {clients}` . 

