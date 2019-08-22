Let's take for example building a chat on the web browser. How we can achieve it using HTTP? Simple, we go to the webpage and we can see the message coming from the server. If we want to see new messages from the server, we have to refresh the page, right? 

But what if we want to keep the browser open and receive the messages coming from the server continuously, anytime a new message arrives, without the need to refresh the browser? Well, we learned that HTTP is stateless, which means that the HTTP connection between a client and server is closed right after the server sends the response.

## Which protocol should we use then?
We know that for exchanging message through the internet we will likely need to use TCP, which is very true for our case too. We also know that the HTTP, as a protocol, allows a special ceremony where if a request header called `Upgrade` is sent to the server, the server may be able to send back a status message called `101 Switching Protocol`. That's all we need to establish a communication upgrade to our "new" protocol.

This "new" protocol is called `Websockets`.

## Websockets
Websockets were created to solve this very problem: allow a client and server communication to establish a persistent connection, then keeping the state (yes, it's a stateful, bidirectional protocol). Now, client and server can exchange information with no need to refresh the browser. 

Our example will have a websocket client, which is a HTML document containing a small piece of Javascript using its Websocket library capabilities. And a websocket server written in Ruby, which is basically a HTTP server which allows `HTTP` protocol being upgrade to `Websockets` protocol. 

Websockets protocol exchanges messages using `frames`. It's not the intent here explaining how Websockets work entirely, but a more detailed explanation can be found on [this post](https://www.honeybadger.io/blog/building-a-simple-websockets-server-from-scratch-in-ruby/). 

So, here our simple tutorial:

1. Get the source code for the server from [here](https://github.com/leandronsp/endinir/blob/master/programming/networking/websockets/ws_server.rb)
2. Here the client html code:
```
 <html>                                                         
   <head>                                                       
     <script>                                                   
       var exampleSocket = new WebSocket("ws://localhost:2000");
                                                                
       exampleSocket.onopen = function (event) {                
         exampleSocket.send("Hello from the Client!");          
       };                                                       
                                                                
       exampleSocket.onmessage = function (event) {             
         console.log(event.data);                               
       }                                                        
     </script>                                                  
   </head>                                                      
 </html>                                                        
```
Now open the HTML file on browser and see the frames (messages) coming in the network tab.
