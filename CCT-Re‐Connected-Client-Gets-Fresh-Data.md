### Problem
When a client disconnects and reconnects (between disconnect and reconnect might 5 minutes or 5 days , and also we don't distinguish between normal client disconnect or network events) it needs to get latest data for the queries it is tracking. 

### Initial Solution (Deprecated)
Write every update on tracked queries to stream and when client connects it re-plays all the actions and gets the final data. 
Problem with this approach is when a client is connected for one day and made thousands of queries and logs off . Until the TTL time these tracked queries will be added to stream which will take lots of memory space (each of these updates includes full JSON value).

### Proposed Solution 
Newly connected client only cares about the latest data so we can ignore all previous updates.
While client is connected it will still get the updates from stream for all the updates. But once we detect client is disconnected we will write its update to Redis instead of stream. It will be written with given scheme :

```
Key     : CCT_CLIENT_UPDATE_{client_name}_{query}_{tracked_key} 
Value   : {JSON_VALUE_OF_TRACKED_KEY}
```

We already have all the data to write into this new key-value pair . So whenever an update happens to tracked query for this disconnected client we will be writing to this key so it will have only latest data .

To prevent any update is not ignored when client is disconnected (whenever it is detected from module) we will also need to read its stream so these updates will not be ignored. But since these updates guarantied to be older than new updates we will check the key for these stream items and only if the key is not existing we will be using these updates from stream.

So whenever a new client connects we can write these updates to its stream and use an another command to deliver these updates.

