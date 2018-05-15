## HTTP Request  
In order to fetch the necessary data a HTTP GET Request is being send to https://api.coinmarketcap.com. This is done manually by first initializing a socket connection and sending the raw GET Request via the stream. To keep things simple the request header used is very minimalist and also doesn't have a body because we don't need to transfer any additional payload: 

**GET /v2/ticker/ HTTP/1.1**  
**Host: api.coinmarketcap.com**  
**Connection: close**  

We're navigating to https://api.coinmarketcap.com/v2/ticker/ and are closing the connection after the website responded, while using the HTTP 1.1.

As a matter of fact coinmarketcap does only allow HTTPS and doesn't support pure HTTP for security reasons, which is why the request needs to be encrypted with SSL/TLS. I therefore made use of the [native-tls](https://github.com/sfackler/rust-native-tls) library which provides methods for SSL encryption.  
***
## Tree Data Structure
