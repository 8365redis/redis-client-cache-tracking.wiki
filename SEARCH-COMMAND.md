# `CCT.FT.SEARCH`

Performs a search using the Redis full-text search command (`FT.SEARCH`) and tracks the keys and queries involved. If the search includes a wildcard query, it tracks all matching queries and adds events to client streams for notifications. Also beside the tracked keys if there is a new key change (updated, newly added or deleted) that matches to the clients query it informs the client (or client tracking group) via redis streams.

## Syntax

`CCT.FT.SEARCH <index> <query> [<additional_arguments>...]`

## Arguments

- **`<index>`** (required):  
  The name of the index on which the search will be performed.

- **`<query>`** (required):  
  The search query string. This can be a specific query or a wildcard search. If a wildcard search (`*`) is used, the query will track all matching keys.
Currently we are only (beside wildcard (*)) supporting single TAG search format. For example `@tag={'search_value'}`

- **`<additional_arguments>`** (optional) **[NOT SUPPORTED]**:  
  Any additional arguments to pass to the `FT.SEARCH` command, such as filters, limiters, or sorters. Currently we don't support these operations , they _might work_ but **not supported**.

## Behavior

1. **Client Registration Check**:  
   - Verifies that the client is registered and connected. If the client is not registered, the command returns an error: `"Not registered client"`.

2. **Executing the Search**:  
   - Forwards the search command to Redis using `FT.SEARCH`, passing the provided index, query, and additional arguments.
   - If the search fails, the command returns an error.

3. **Processing Search Results**:  
   - Parses the search result and returns the total count of matches.
   - For each matching result, it stores the key and corresponding values.

4. **Tracking Wildcard or Specific Queries**:  
   - If the search query is a wildcard (`*`), the search is marked as a wildcard search. The `FT_SEARCH_REDIS_COMMAND` tracks the index and query using `Add_Tracking_Wildcard_Query`.
   - If it is a specific query, the command tracks individual keys and queries using `Add_Tracking_Query` and `Add_Tracking_Key`.

5. **Sending Notifications to Other Clients**:  
   - Retrieves other clients in the same tracking group and sends stream notifications to them if there are any, excluding the current client.
   - The stream events are created using `Add_Event_To_Stream`, and each stream contains information about the query and matched keys.

## Return

- Returns the array of search results on success, including the number of matches and the corresponding key-value pairs.
- Returns an error if:
  - The client is not registered.
  - The search fails or returns an invalid result.

## Example
`CCT.FT.SEARCH myIndex "*" `

Performs a wildcard search on the index `myIndex` and tracks all matching queries.

`CCT.FT.SEARCH myIndex "@tag={'search_value'}" `

Searches for the query `"myQuery"` on the index `myIndex` and tracks the specific keys involved.

