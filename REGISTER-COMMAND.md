# `CCT.REGISTER`

Registers a client to a query tracking system and sets up a Redis stream for the client to receive updates when the key associated with a query changes.

## Syntax

`CCT.REGISTER <client_name> [<client_tracking_group>] [<query_ttl>]`

## Arguments

- **`<client_name>`** (required):  
  The name of the client that will be registered for query tracking. This name is used to identify the client and create a stream for notifications.
  
- **`<client_tracking_group>`** (optional):  
  A string representing the group name under which the client's tracking information will be maintained. If this argument is not provided, the `client_name` will be used as the tracking group name by default.

- **`<query_ttl>`** (optional):  
  The time-to-live (TTL) for the query in seconds. If not provided, a default TTL value will be used. This TTL sets the lifespan for the query results in the cache.This parameter must always come after `<client_tracking_group>` parameter. 

## Behavior

1. **Client Registration**:
   - Registers the client by the provided `client_name` and assigns a unique client ID.
   - Sets the client’s name using `RedisModule_SetClientNameById`.
   
2. **Tracking Group**:
   - If `client_tracking_group` is provided, it will be used to manage the client's query group.
   - If `client_tracking_group` is not provided, the command defaults to using the `client_name` as the tracking group name.
   - Adds the client to the specified tracking group.

3. **Query TTL**:
   - If the `query_ttl` is specified, it sets the TTL for the client's query data.
   - If not specified, a default TTL value is applied (derived from a configuration).

4. **Stream Creation**:
   - If a stream associated with the `client_name` already exists, it will be deleted.
   - A new Redis stream is created for the client, where changes to the query will be published.

5. **Snapshot Delivery**:
   - Initiates the process to send a snapshot of the data to the client via the Redis stream.

## Return

- Returns `OK` on successful registration and setup.
- Returns an error if:
  - The wrong number of arguments is provided.
  - The client name cannot be set.
  - The TTL value is invalid.
  - The stream creation fails.

## Example

`CCT.REGISTER client_1 group_1 3600`

Registers `client_1` to tracking group `group_1` with a query TTL of `3600` seconds (1 hour).
