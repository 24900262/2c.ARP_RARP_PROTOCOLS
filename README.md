# 2c.SIMULATING ARP /RARP PROTOCOLS

## AIM
To write a python program for simulating ARP protocols using TCP.

## ALGORITHM:

## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.

## PROGRAM - ARP

# server.py

```py
import socket

s = socket.socket()
s.bind(('localhost', 8001))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Client connected:", addr)

address = {
    "165.165.80.80": "6A:08:AA:C2",
    "165.165.79.1": "8A:BC:E3:FA"
}

while True:
    ip = c.recv(1024).decode()

    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
```

# client.py

```py
import socket

s = socket.socket()
s.connect(('localhost', 8001))

while True:
    ip = input("Enter logical Address: ")

    s.send(ip.encode())

    print("MAC Address:", s.recv(1024).decode())
```

## OUPUT - ARP
<img width="1648" height="965" alt="Screenshot 2026-11-19 090027" src="https://github.com/user-attachments/assets/4577d007-e0e1-4c20-a647-49f62d4c0f78" />

## PROGRAM - RARP

# server.py

```py
import socket

s = socket.socket()
s.bind(('localhost', 8001))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Client connected")

address = {
    "6A:08:AA:C2": "192.168.1.100",
    "8A:BC:E3:FA": "192.168.1.99"
}

while True:
    mac = c.recv(1024).decode()

    if not mac:
        break

    try:
        c.send(address[mac].encode())
    except KeyError:
        c.send("Not Found".encode())

```

# client.py

```
import socket

s = socket.socket()
s.connect(('localhost', 8001))

while True:
    mac = input("Enter MAC Address: ")

    s.send(mac.encode())

    print("Logical Address:", s.recv(1024).decode())
```

## OUPUT -RARP
<img width="1646" height="983" alt="Screenshot 2026-11-19 084617" src="https://github.com/user-attachments/assets/f22c2b48-3e9d-4ff1-a3c1-2ed1fc270985" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
