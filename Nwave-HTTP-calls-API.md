# HTTP(S)-calls technology description
HTTP(S)-calls is the method of data transfer between to computers in the Internet. All you need for receive data by HTTP/HTTPS call is a server connected to the Internet and simple HTTP-application, which can process standard HTTP-requests. [Nwave-API](https://nwave.io/parking-software/) supports all most useable features of HTTP/HTTPS call technology. 
## HTTP-requests
HTTP/HTTPS-request is request from Nwave server to client's server. Client can receive data by one of three methods also Nwave-API supports customization of request path, request arguments, HTTP-headers and request body.
## Request methods
Nwave-API support three HTTP(S)-request methods:
* GET
* POST
* PUT

If you use GET method, you will receive data in request arguments. Request arguments is a dictionary of keys and values, which starts from sign "?" and separated by signs "&". In example you can see  GET-request with two arguments which named "arg1" and "arg2" and have values "value1 and value2":
```
GET /path/to/page?arg1=value1&arg2=value2
```
POST request and PUT request are able for sending data in request body. Request body can contain big size information. Often users use JSON format for send data in request body. In next example you can see POST request which contains same information as in previous example:
```
POST /path/to/page
 
 
{"arg1":"value1", "arg2":"value2"}
```
Also you can combine sending data in request arguments and request body when you use POST or PUT request methods:
```
PUT /path/to/page?arg1=value1
 
 
{"arg2":"value2", ..., "argN":"valueN"}
```

## Request headers
Request headers are pairs of key and value. Request can contain some headers or it can be sent without headers. Often headers uses for sending authorization information or type of sending content.
In next  example you can see POST request with two headers, which contain data about authorization and content type:
```
POST /path/to/page?arg1=value1
X-Auth-Token:  hHOO8mh7tOm7YPynTo8YMp9myO
Content-Type: applicztion/json
 
{"arg2":"value2", ..., "argN":"valueN"}
```

# Response
HTTP(S) response uses for server responding on request. HTTP(S) response have two parts: response code and response body. Response code is coded information about request processing status. Response body is used for sending result of processing of request.
Two examples of HTTP(S)-responses:
```
200
OK
```
```
404
{"code":404, "type":"error", "message":"Content not found"}
```

# Syntax
## Template syntax
Basical Nwave-API syntax is very easy. It consists from several base templates, which will be processed for each message for representing actual data.

Basical tamplates:
* {message_time} - time of message arrival to base station, UNIX time in seconds
* {received_time} - time of message arrival to Nwave server , UNIX time in seconds
* {device_id} - decimal sensor ID
* {modem_id} - heximal sensor ID, ASCII string
* {signal} - signal strength in dB
* {station_id} - station ID received the message
* {data} - payload received, ASCII string
* {custom_id} - custom device ID , ASCII string
* {latitude} - latitude of modem
* {longitude} - longitude of modems

Example:\
If you have configured call which look like:
```
PUT /your/site?device={modem_id}
 
 
{"data":"{data}", "time":{received_time}}
```
And when station will receive message from sensor 1EF59 which contains data "01A5" Nwave server will send next call:
```
PUT /your/site?device=1EF59
Content-Type: application/json
 
 
{"data":"01A5", "time":176874768765}
```
## Operations in templates
Nwave-API supports 4 types of operations on templates:
### Arithmetic operations and bit operations
You can use arithmetic and bit operations with non-string types:\
{message_time + 180} - if messages_time is 1000, then result of this operation is 1180\
{signal**2} - if signal is 4, then result is 16\

Available operations:
\+ \- addition \
\- \- substractioin \
\* \- multiplication \
\/ \- division \
\** \- power \
\| \- bitwise or \
\& \- bitwise and \
\^ \- bitwise xor
### Index operations over strings
* **{data[5]}** - get 6th symbol of data
* **{data[:5]}** - get symbols from the beginning of payload to 5th
* **{data[5:]}** - get symbols from 6th to end of payload
* **{data[2:5]}** - get symbols from 3rd to 5th
* **{int(data,16)}** - convert HEX string to integer string
### Logical operation
Syntax of logical operation look like ternary operator:\
value_if_true if conditioin else value_if_false
Example:\
If you you want to receive string "is_zero" if first symbol of messages payload is "0" and receive "is_not_zero" in other cases you can yous this code:
```
PUT /your/site
 
 
{"first_symbol":"{'is_zero' if data[0] == '0' else 'is_not_zero'}"}
```
### Type operations
You can convert template to other type with by using next operations:\
**int(hex_str, 16)** - convert HEX-string to integer value\
**int(dec_str, 10)** - convert DEC-string to integer value\
**str(int)** - integer value to DEC-string\
### Example:
You can get decimal value of second byte of message payload:
```
{int(data[2:4], 16)}
```
### Receiving [parking space sensor](https://nwave.io/smart-parking-sensor/) status
Parking status is placed in low bit in second byte. You can get value of parking status with using of this code:
```
{int(data[2:4],16)) & 1}
```
### Examples
Template of GET-request which contains 0 if parking status is free or 1 if parking status is occupied:
```
GET /your/site?park_status={int(data[2:4],16)) & 1}
```
Template of POST-request which contains word "free" if parking status is free or word "occupied" if parking status is occupied:
```
POST /your/site
 
 
{"parking status": "{'occupied' if (int(data[2:4],16)) & 1) == 1 else 'free'}"}
```