The World Wide Web is a world full of magic where unicorns might live in. It runs over the Internet and the following terms appear:

- HTTP: protocol written on top of TCP, used to share resources full of Hypermedia content
- HTML: a markup language used to structure how the Hypermedia content looks like
- CSS: a stylesheet language used to give your Hypermedia content some...style!
- Javascript: a programming language used make your Hypermedia content not appear so static
- Website: a device located somewhere on the Internet which will host your webpages containing your Hypermedia content

## Your first HTTP client-server communication
On previous topics we created a TCP client-server. What about if we want to send the same message `Hello from the Server!` to the client, but making it "bolder"?. We have to wrap the content in an advanced type of content called "Hypermedia" content. 

Let's see how it looks like. First create a HTTP Server:
```
require 'socket'                                                              
                                                                              
# opens a new Socket (channel) on the port 2000, using the TCP protocol       
socket = TCPServer.new(2000)                                                  
                                                                              
puts 'Listening to the port 2000...'                                          
                                                                              
# loop forever listening to all connections through the opened socket         
while client = socket.accept                                                  
  # starting the HTTP ceremony (boring :S)                                    
  # waiting for the client to send the first message of the ceremony          
  request = client.gets                                                       
  puts request                                                                
                                                                              
  # sends messages to the connection                                          
  client.print "HTTP/1.1 200\r\n"                                             
  client.print "Content-Type: text/html\r\n"                                  
  client.print "\r\n"                                                         
  client.print "<b>Hello from the Server!</b>" # our Hypermedia content (HTML)
                                                                              
  # closes the connection with the client                                     
  client.close                                                                
end                                                                           
```
Cool, now the server is waiting for HTTP requests on the port 2000...
And now, the client that wants to start a HTTP ceremony:
```
require 'socket'                                                           
                                                                           
# connects to the Socket (channel) on the port 2000, using the TCP protocol
# if the socket is not opened, it will raise a connection refused error    
socket = TCPSocket.new('localhost', 2000)                                  
                                                                           
# sends a message to the socket like                                       
# "Hey Server, I'm going to start a HTTP ceremony"                         
socket.puts "GET / HTTP/1.1\r\n"                                           
socket.puts "\r\n"                                                         
                                                                           
# reads all the information from the socket                                
while line = socket.gets                                                   
  puts line                                                                
end                                                                        
                                                                           
# releases the connection                                                  
socket.close                                                               
```
Run the script and see the message coming to the terminal. Please not that in the HTTP protocol:
- the client sends a message asking for the content. This message contains the protocol version and headers which send extra information to the server
- the server is required to wait the message from the client
- the server responds using the rules defined on the HTTP protocol
- server closes the connection with *that* specific client, like in TCP
- like TCP, HTTP is also stateless

However, we are not seeing the message "bold", because the terminal wasn't made for that purpose. We need some application that is powered by a rendering engine, which will interpret our Hypermedia content. 

Such client application is called `Web Browser`. Open your favourite browser and go to `http://localhost:2000`. 

Cool, isn't it? This is Web at its simplest.
