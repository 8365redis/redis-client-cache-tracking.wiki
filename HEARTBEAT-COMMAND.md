# `HEARTBEAT_REDIS_COMMAND`

Updates the client's TTL (Time to Live) in the query tracking system. Optionally, it trims the Redis stream from a specified Stream ID.

## Syntax

`HEARTBEAT_REDIS_COMMAND [<stream_id>]`


## Arguments

- **`<stream_id>`** (optional):  
  The ID of the stream entry from which the Redis stream will be trimmed. If provided, the command will attempt to trim the stream starting from the given `stream_id`.

## Behavior

1. **Client Registration Check**:  
   - Retrieves the client name and checks if the client is connected.
   - If the client is not registered, it logs a warning and returns an error: `"Not registered client"`.

2. **TTL Update**:  
   - Regardless of whether the client is connected, the TTL is updated using `Update_Client_TTL`.  
   - If the TTL update fails, it logs an error and returns the message: `"Updating the TTL failed"`.

3. **Stream Trimming** (Optional):  
   - If the optional `stream_id` is provided, the command attempts to trim the client's stream starting from the specified `stream_id`.
   - If the trim operation fails, it returns the error: `"Trim with given Stream ID failed"`.

4. **Success Response**:  
   - On successful execution of the heartbeat, the command returns `"OK"`.

## Return

- Returns `OK` on success.
- Returns an error if:
  - The client is not registered.
  - The TTL update fails.
  - Stream trimming fails with an invalid or erroneous `stream_id`.

## Example

`HEARTBEAT_REDIS_COMMAND`

This example updates the client's TTL without trimming the stream.

HEARTBEAT_REDIS_COMMAND 123456-0

This example updates the client's TTL and trims the stream starting from the stream entry with ID `123456-0`.


