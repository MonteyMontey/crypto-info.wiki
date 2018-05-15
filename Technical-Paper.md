## HTTP Request  
In order to fetch the necessary data a HTTP GET Request is being send to https://api.coinmarketcap.com. This is done manually by first initializing a socket connection and sending the raw GET Request via the stream. To keep things simple the request header used is very minimalist and also doesn't have a body because we don't need to transfer any additional payload: 

**GET /v2/ticker/ HTTP/1.1**  
**Host: api.coinmarketcap.com**  
**Connection: close**  

We're navigating to https://api.coinmarketcap.com/v2/ticker/ and are closing the connection after the website responded, while using the HTTP 1.1.  


