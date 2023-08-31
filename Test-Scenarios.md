# New Key

### New key added , doesn’t affect any query

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{bbb}"
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    Note right of C: -Newly added data doesn't match any query<br/>-No new key tracked<br/>-Nothing written to client stream
```

### New key added, affects query q1
```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{bbb}"
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "bbb"}'
    R->>C: 'users:1':'{"ID": "user_id1", "PASSPORT": "bbb"}'
    Note right of C: -Newly added data matches query {2} <br/>-New key (users:1) is tracked<br/>-Notification for new key written to client stream
```

# Updated Key

### Key’s value updated, old value doesn’t affect any query, new value doesn’t affect any query

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{bbb}"
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "ccc"}'
    Note right of C: -Updated data doesn't match any query<br/>-No new key tracked<br/>-Nothing written to client stream
```

### Key’s value updated, old value doesn’t affect any query, new value affects query q1

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{bbb}"
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "bbb"}'
    R->>C: 'users:1':'{"ID": "user_id1", "PASSPORT": "bbb"}'
    Note right of C: -Updated data matches query{3} <br/>-Updated key (users:1) is tracked <br/>-New data{5} is written to client stream
```

### Key’s value updated, old value affects query q1, new value doesn’t affect any query

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{aaa}"
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "ccc"}'
    R->>C: 'users:1':'{"ID": "user_id1", "PASSPORT": "ccc"}'
    Note right of C: -Updated data doesn't match any query <br/>-Updated key (users:1) no more tracked <br/>-New data{5} is written to client stream for last time
```

### Key’s value updated, old value affects query q1, new value affects q2

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Client1
    participant C2 as Client2
    participant R as Redis
    participant P as Producer
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    C1->>R: CCT.REGISTER app1
    C2->>R: CCT.REGISTER app1
    C1->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{aaa}"
    C1->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{bbb}"
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "bbb"}'
    R->>C1: 'users:1':'{"ID": "user_id1", "PASSPORT": "bbb"}'
    R->>C2: 'users:1':'{"ID": "user_id1", "PASSPORT": "bbb"}'
    Note right of C2: -Updated data match query {5} <br/>-Updated key (users:1) is still tracked <br/>-New data {7 & 8} is written to both client stream (For Client1 last time)
```

# Deleted Key

### Key deleted, doesn’t affect any query

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    P->>R: JSON.SET users:2 $ '{"ID": "user_id2", "PASSPORT": "bbb"}'
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{ccc}"
    P->>R: JSON.DEL users:1
    Note right of C: -Deleted data doesn't match any query <br/>-Deleted key is not tracked <br/>-No new data is written to stream 
```

### Key deleted, affects query q1

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as Redis
    participant P as Producer
    P->>R: JSON.SET users:1 $ '{"ID": "user_id1", "PASSPORT": "aaa"}'
    P->>R: JSON.SET users:2 $ '{"ID": "user_id2", "PASSPORT": "bbb"}'
    C->>R: CCT.REGISTER app1
    C->>R: CCT.FT.SEARCH userIndex "@PASSPORT:{aaa}"
    P->>R: JSON.DEL users:1
    R->>C: 'users:1':''
    Note right of C: -Deleted data matches previous query <br/>-Deleted key is no more tracked <br/>-Notification is send to client with empty data<br/>-Query is still tracked 
```
