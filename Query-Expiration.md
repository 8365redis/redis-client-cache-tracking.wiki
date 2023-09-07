### Problem
We need to expire the queries per client to prevent to tracking all dataset , bloating the memory and performance issues that might arise with continues usage. 

## Current Implementation
We are tracking per query (key) to mapping a set of clients. And because Redis doesn't provide any mechanism (and not planning to do ever) expire elements in set we can't expire clients one by one.

## Proposal
* Instead of holding query - client mapping with `key -> {set}` we can do this : `query:client_name -> {value}` as key/value pair .
Value will be the tracked keys as a set. 

