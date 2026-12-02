# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
server.py
```
import socket

port = 60000
s = socket.socket()
host = socket.gethostname()
s.bind((host, port))
s.listen(5)

while True:
    conn, addr = s.accept()
    data = conn.recv(1024)
    print("Server received", repr(data))

    filename = "sample.txt"
    with open(filename, "rb") as f:
        l = f.read(1024)
        while l:
            conn.send(l)
            print("Sent", repr(l))
            l = f.read(1024)

    print("Done sending")
    conn.send("Thank you for connecting".encode())
    conn.close()
```
client.py
```
import socket 
s=socket.socket() 
s.connect(('localhost',8000)) 
while True: 
    msg=input("Client > ") 
    s.send(msg.encode()) 
    print("Server > ",s.recv(1024).decode())
```
## OUPUT

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
