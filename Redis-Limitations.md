### Max Client Count
Default maximum number is 10000 but it is configurable. It actually depends on memory of the Redis server.
```
127.0.0.1:6379> config get maxclients
1) "maxclients"
2) "10000"
```

### Max stream Number
Maximum number of the streams are same like any other keys. (2 ^ 32) So as long as Redis server has memory it will have as much as streams.
[Source](https://stackoverflow.com/a/57165395)

