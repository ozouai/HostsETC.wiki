# NodeJS API Server

The API server is a NodeJS server bundled with EncloseJS. It enables the manipulation of the hosts file over an HTTP based API.

The server needs to be run with administrative permissions, else it will fail when attempting to write a new hosts file.

The API Server also validates the hosts attempting to be edited. If the option (-restricted) is passed, an embedded list of blocked hosts will be loaded and records will not be made for those hosts. This provides some security against malicious host file editing.

On some platforms, there are entries that the system is dependent on and should not be changed. When a record is loaded from the hosts file, it will be checked to see if it matches one of the system dependent entries. If it does then a modifier (locked) will be added to the record to prevent it from being edited.

## The HostFile Class

A custom class provides the abstraction between a code editable entry and the raw file. It also provides validation and security to the hosts file. More to come later.

## API

`GET /hosts`

Returns a textual representation of the current in-memory hostfile

___

`GET /restrictedHosts`

Return a JSON array of strings. These are the hosts that the server will not allow records to be made for.

___

`GET /editLine/(line)/(key)/(value)`

Edits an entry. Parameters:
* (line) : The line number to edit 
* (key) : The parameter of the entry to edit. (addr, ipaddr, comment, active)
* (value) : The new value

If the value does not validate, the server will return a response code other than success.

___

```
POST /createEntry
ipaddr
addr
comment
```

Creates a newline record with the specified parameters. Will return `{line:XXX}` if successful or an error if not.

___

`GET /commit`

Stores the in-memory hosts file to the disk

___

`GET /hostsJSON`

Returns a JSON representation of the in-memory hosts file.

___

`GET /systemHosts`

Returns the hostfile stored on the disk.