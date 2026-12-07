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
import os

port = 60000
s = socket.socket()
host = '127.0.0.1'

s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind((host, port))

print('Server started on host:', host)
s.listen(5)

print('Waiting for connection...')

while True:
    conn, addr = s.accept()

    print('Connected to:', addr)

    data = conn.recv(1024)
    print('Server received:', repr(data))

    filename = os.path.join(os.path.dirname(__file__), 'mytext.txt')

    with open(filename, 'rb') as f:
        l = f.read(1024)

        while l:
            conn.sendall(l)
            print('Sent:', repr(l))
            l = f.read(1024)

    print('Done sending')

    conn.shutdown(socket.SHUT_WR)
    conn.close()
```
client.py
```
import socket

s = socket.socket()

host = '127.0.0.1'
port = 60000

s.connect((host, port))

s.send("Hello server!".encode())

with open('received_file', 'wb') as f:
    while True:
        print('Receiving data...')

        data = s.recv(1024)

        if not data:
            break

        print('data=', data)
        f.write(data)

print('Successfully get the file')

s.close()

print('Connection closed')
```
## OUPUT
<img width="1346" height="770" alt="image" src="https://github.com/user-attachments/assets/5b7d873e-d8f2-47be-9623-12d52877ba0a" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
