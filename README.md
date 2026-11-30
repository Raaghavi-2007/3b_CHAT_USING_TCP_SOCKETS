# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM:
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python.
2. Create a socket connection to using the socket module.
3. 3. Bind the server to an IP address and port number.  
4. Listen for incoming client connections.  
5. Accept the client connection from the server.  
6. Send message to the client and receive the message from the client using the Socket module in
 server.
7. Send and receive the message using the send function in socket.
8. Use the send() and recv() functions for communication.  
9. Close the socket connection after communication ends.  
## PROGRAM:
### Server Program:
```
import socket 
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM) 
host = '127.0.0.1' 
port = 5000 
server_socket.bind((host, port)) 

server_socket.listen(1) 
print("Waiting for client connection...") 

client_socket, addr = server_socket.accept() 
print("Connected to:", addr) 
while True:
    client_message = client_socket.recv(1024).decode()
    print("Client:", client_message)
    if client_message.lower() == "bye":
        break
    message = input("Server: ")
    client_socket.send(message.encode())
    if message.lower() == "bye":
        break  
client_socket.close() 
server_socket.close()
```

### Client Program:
```
import socket 

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM) 

host = '127.0.0.1' 
port = 5000 

client_socket.connect((host, port)) 
print("Connected to server") 
while True:
    message = input("Client: ")
    client_socket.send(message.encode())
    if message.lower() == "bye":
        break
    server_message = client_socket.recv(1024).decode()
    print("Server:", server_message)
    if server_message.lower() == "bye":
        break 

client_socket.close()
```
## OUPUT:
### Server Output:
<img width="1920" height="1080" alt="Screenshot (217)" src="https://github.com/user-attachments/assets/bc3fd481-c285-4546-8937-912b5815d353" />

### Client Output:
<img width="1920" height="1080" alt="Screenshot (218)" src="https://github.com/user-attachments/assets/1a549fd9-f126-4652-875b-b4eaab0bbc2d" />

## RESULT:
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
