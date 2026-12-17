# key-value-store-project
Dependency free key value store written in Java accessed over HTTP. 

## Purpose 
Store items on a separate server, have easy access to permanent storage, and allow for multiple concurrent clients

## How it works
- Client sends command over http(Can be either 'PUT', 'GET', or 'DELETE')
- All commands except 'GET' are writes
- Writes are appended to a log file first and then update our server's live hashmap
- Upon completion of a write and hashmap update the server returns success indicating expected behavior 
- Reads return not found or a value given 'GET' command 
  
## Startup
- On server startup, the log file is replayed in order to build the live hashmap 
- Server keeps a live count of redundant records

## Cleaning 
- If our redundant records count goes above a threshold the server writes all of the hashmap's contents to a new file as 'PUT' commands
- It then forces this to disk and renames are new file over the old one 
- Counter is reset
- Writes are blocked while cleaning runs

## Limitations 
- Limited to a single node
- Must fit in memory 

