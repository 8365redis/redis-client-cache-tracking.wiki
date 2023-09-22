Currently query tracking working with some limitations because we need to parse the request and response manually in our module before we can forward it to Redis and when we get a reply from the Redis.
In this document we can keep track of these limitations and work on solution ideas if needed: 

These limitations : 

#### QUERY STRING 

* Currently we are parsing query with very limited sense and only allowing `TAG` type
* Only one `TAG` search so followings are not supported:
   * `CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id1 | user_id2}"` -> This is `OR`
   * `CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id1} @User\\.Address\\.ID:{user_id2}"` -> This is `AND`
* Currently array based indexes are not supported and they will be ignored
* Supported standard/basic queries : 
```
CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id1}"
CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id2}"
CCT.FT.SEARCH usersJsonIdx "@User\\.Address\\.ID:{add_id3}"
CCT.FT.SEARCH usersJsonIdx "@User\\.PASSPORT:{ddd\\-dd\\-dd}"
```
* Not supported (currently) queries:
```
CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id1}"
CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id1 | user_id2}"
CCT.FT.SEARCH usersJsonIdx "@User\\.ID:{user_id1} @User\\.ID:{user_id2}"
CCT.FT.SEARCH usersJsonIdx "@User\\.PASSPORT:{ccc\\-cc\\-cc} @User\\.Address\\.ID:{add_id3}"
CCT.FT.SEARCH usersJsonIdx "@User\\.PASSPORT:{ccc\\-cc\\-cc} @User\\.Address\\.ID:{add_id3} @User\\.ID:{user_id3}"
```


#### INDEX
* Currently even though query parsing and other parts index agnostic , current implementation only allows single index . When we are tracking queries we don't put index data so it is in single index mode. Multiple index support would require more implementation. 

#### DATA INPUT
* By data input it means that how we `put` a new data or `update` the existing data into the `Redis` , currently we are only tracking for the `json.set` event for query tracking , we can't make it generic (for all events) so we need to know how the client is writing to `Redis`
 
#### SEARCH RETURN COUNT
* In the server side we don't change the query as return size for default search is 10 which could be increased by client with `LIMIT OFFSET NUM` . Server side is tested with multiple values and working for different return counts.
More info : https://redis.io/commands/ft.search/



