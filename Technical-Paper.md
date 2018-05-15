## HTTP Request  
In order to fetch the necessary data a HTTP GET Request is being send to https://api.coinmarketcap.com. This is done manually by first initializing a socket connection and sending the raw GET Request via the TCP stream. To keep things simple the request header used is very minimalist and also doesn't have a body because we don't need to transfer any additional payload: 

**GET /v2/ticker/ HTTP/1.1**  
**Host: api.coinmarketcap.com**  
**Connection: close**  

As seen in the header above, we're navigating to https://api.coinmarketcap.com/v2/ticker/ and are closing the connection after the website responded, while using the HTTP 1.1. Then we are parsing the response for it's content with a little bit of help from the [minihttpse library](https://github.com/p00s/minihttpse).

As a matter of fact coinmarketcap does only allow HTTPS and doesn't support pure HTTP for security reasons, which is why the request needs to be encrypted with SSL/TLS. I therefore made use of the [native-tls](https://github.com/sfackler/rust-native-tls) library which provides methods for SSL encryption.  
***
## Tree Data Structure  
After the request the received data it is being stored in a self implemented tree structure. I therefore created an object called "Node". This object does contain it's own value and two other "Node" objects, called left node and right node.  

![tree data structure illustration](https://www.tutorialspoint.com/data_structures_algorithms/images/binary_tree.jpg)   

For instance to create the tree structure example above, I then could create a node that contains "A" as it's value with a left node that contains "B" as it's value and a right node that contains "C" as it's value. Node A could then be seen as the masternode.  

In order to insert data, I created a method which stores the data inside the tree and extends it by creating more nodes if needed. To output the data I implemented the [tree traversal method](https://en.wikipedia.org/wiki/Tree_traversal) "Inorder" which prints the data in the correct order which is defined by a parameter by recursively going through all nodes.  

And advantage of implementing the tree structure by oneself is that I could design it in a way that it natively stores Value Objects (which is a JSON object in Rust, see [library](https://github.com/serde-rs/json)) which was pretty convenient.  
***

