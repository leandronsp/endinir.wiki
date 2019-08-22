## Client-Server model
A Client-Server is consisted of two different pieces of hardware connected over a computer network. 

## Request-Response format
One of the ways to achieve the client-server communication is through Request-Response format. There are other ways such as Broadcasting, but we will focus on client-server which is broadly used throughout computer networks.

## What is a computer network?
A computer network is a set of computers interconnected through data links allowing them to exchange information. A "Local network" is private whereas the "Internet" is a global public network. Another type of network is the "Darknet", which is built on top of the Internet and is used for anonymous purposes. 

## Internet
A global interconnected public network consisted by distributed applications. It uses a protocol to transport and carry all the information exchanged between devices, called TCP/IP, or TCP. Each devise has its own unique IP address used to deliver messages across the global network.

## Network applications
There are several network applications what can be used to exchange information across a computer network. Depending on the network type, applications and protocols may vary. Here some examples of applications used on the "Internet" network.

- Email: used for instant messaging between devices
- File sharing: used to share distributed files
- World Wide Web (www): a set of applications and protocols used for organising and sharing resources with multimedia content (Hypertext). Here, protocols like HTTP appear and markup languages like HTML take place

## Your first Internet communication in Ruby
We can use our computer to simulate a client-server communication over the Internet. Despite of this communication not going "to" the internet, it uses the same protocol, called TCP.

A TCP communication basically has to cover three main steps:
1. Server opens a socket (file descriptor) to some port on the machine
2. Server waits for client connections on the socket. When some client connects, the server responds
3. The server closes the connection with the client and goes back to the Step 2 waiting for more connections on the socket

First, we need to create our TCP Server:
```
require 'socket'                                                       
                                                                       
# opens a new Socket (channel) on the port 2000, using the TCP protocol
socket = TCPServer.new(2000)                                           
                                                                       
puts 'Listening to the port 2000...'                                   
                                                                       
# loop forever listening to all connections through the opened socket  
while client = socket.accept                                           
  # sends a message to the connection                                  
  client.puts 'Hello from the Server!'                                 
  # closes the connection with the client                              
  client.close                                                         
end                                                                    
```
After running the script, the server will start and will block waiting for connections on the socket.
Now, we create our TCP Client which will connect to the server:
```
require 'socket'                                                            
                                                                            
# connects to the Socket (channel) on the port 2000, using the TCP protocol 
# if the socket is not opened, it will raise a connection refused error     
socket = TCPSocket.new('localhost', 2000)                                   
                                                                            
# reads all the information from the socket                                 
while line = socket.gets                                                    
  puts line                                                                 
end                                                                         
                                                                            
# releases the connection                                                   
socket.close                                                                
```
After running the script, we may be able to see the message `Hello from the Server!`. Please note that:
- the client connects, receives a message and finishes its work
- the server sends the message to the client and closes the connection with *THAT* specific client
- because of the connection always being closed after the server response, any information exchanged between client and server on top of TCP is stateless, which means the state on the previous connection is "forgotten", unless the *client* "persists" that information somewhere in its machine.