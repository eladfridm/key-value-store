# key-value-store-project
Dependenciless key value store written in Java accessed over HTTP. 

## Purpose 
Store items on a separate server, have easy access to permanent storage, and allow for multiple different edits to occur at the same time

## How it works
- Client sends command over http(Can be either 'PUT', 'GET', or 'DELETE')
- All commands are writes 
- Writes are appended to a log file and then update our server's live hashmap
- Upon completion of a write and hashmap update the server returns success indicating expected behavior 
- Reads return "Not found..." or a value given |'GET' key| command
  
## Startup
- On server startup, log file is read and data is then adjusts the live hashmap based on this
- Server keeps a live count of non 'PUT' commands found in log file 

## Cleaning 
- If our non 'PUT' command count goes above a threshold the server writes all of the hashmap's contents to an empty file as 'PUT' commands
- It then removes our old file and makes the new file our main log
- Counter is reset
{All commands are delayed held while this is completed} 

## Limitations 
- limited to a single node

