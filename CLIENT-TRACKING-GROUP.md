# Client Tracking Group Overview

The **Client Tracking Group** feature allows multiple clients to share and track the same queries simultaneously. If a member of a tracking group makes a query, that query is tracked by all members of the group. The initial query is also sent to other members (excluding the client that made the query), ensuring that all clients are aware of the query.

## Key Features

- **Tracking Group Setup in `REGISTER` Command**:  
  Clients are assigned to a tracking group upon registration via the `REGISTER` command.
  
- **Default Tracking Group**:  
  Every client is part of a tracking group, even if no specific group is specified during the `REGISTER` command. By default, the client's tracking group will be set to their client name.  
  Example:  
  `REGISTER app1` will result in a tracking group named `app1`.

- **Metadata and Client Names**:  
  While all tracking is done via tracking groups, the client name will still appear in the metadata. This is expected since, by default, the client name is used as the tracking group name.

- **Tracking Group in Memory**:  
  The tracking group information is stored in the module's memory. If the module restarts, this information is lost. However, this is not an issue, as clients are required to re-register after a restart.

## Example Scenarios

1. **Client Registers with a Custom Tracking Group**:  
   If client `app1` registers with the tracking group `grp1` and then disconnects, it will lose the previous tracking information upon re-registration without specifying a tracking group. In this case, the client will be assigned a default tracking group (`app1`), and all previous tracking data is lost.

2. **Re-registering with the Same Tracking Group**:  
   If client `app1` registers with the tracking group `grp1`, disconnects, and later re-registers with the same tracking group (`grp1`), the client will retain its previous tracking information from the last snapshot.
