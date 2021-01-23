# Server Protocol
> This explains the protocol that the server and client use to communicate with each other.

The protocol is based on the REST API.

## Paths
### `GET` /
The root (`/`) is used to check if the server is enabled.
The server must return `302 Found` if it is on. A server that returns something else is not a valid server.

### `GET` /system
This returns basic system info.

The response is defined in `src/protobuf/server.proto`. 
https://github.com/Link1J/Bakaneko/blob/854f3265533949d9a6a433d83bd731f18edcb65c/src/protobuf/server.proto#L7-L16

### `GET` /updates
This returns the any software that needs updates.

The response is defined in `src/protobuf/updates.proto`. https://github.com/Link1J/Bakaneko/blob/854f3265533949d9a6a433d83bd731f18edcb65c/src/protobuf/updates.proto#L7-L9

### `GET` /drives
This returns all connected drives.

The response is defined in `src/protobuf/drives.proto`. 
https://github.com/Link1J/Bakaneko/blob/854f3265533949d9a6a433d83bd731f18edcb65c/src/protobuf/drives.proto#L7-L9

## Headers
These are some http headers supported by the protocol in all requests.
### Content-Type
#### From Client
Defines the format that the response's data should be in.

#### From Server
Defines the format of the data that the server is sending.

### Protobuf-Type
#### From Client
Not supported

#### From Server
When `Content-Type` is `application/x-protobuf`, then this header contains the Protobuf message type.
This header is not valid when `Content-Type` is not `application/x-protobuf`.

## Return Codes
### 200 OK
This is returned when the server handled the request successfully.

### 404 Not Found
This is returned when the server does not know what you want it to do.
This likely means that the server has no understanding of this path.

### 501 Not Implemented
This is returned when the server can not collect information for this path.
A Client may chose to not display a header for this path. 
This should not be used as a failure condition for unknown paths, that is the job of `404 Not Found`.

### 415 Unsupported Media Type
This is returned by a sever if it does not know how to format the information for you or how you formatted the info.
Current supported response formats
- `text/plain`
- `application/x-protobuf`

### 302 Found
This is returned by a sever when sending a request to the root, to show that this is a valid server.
