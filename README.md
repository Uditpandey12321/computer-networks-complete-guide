# 🌐 Client-Server Architecture & How Connections Are Established

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=00C7FF&center=true&vCenter=true&width=800&lines=Understanding+Client-Server+Architecture;How+the+Internet+Actually+Works;DNS+%7C+TCP+%7C+TLS+%7C+HTTP;From+Browser+to+Backend+and+Back](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=600\&size=24\&pause=1000\&color=00C7FF\&center=true\&vCenter=true\&width=800\&lines=Understanding+Client-Server+Architecture;How+the+Internet+Actually+Works;DNS+%7C+TCP+%7C+TLS+%7C+HTTP;From+Browser+to+Backend+and+Back)!" alt="Animated typing header" />
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Domain-Computer%20Networks-blue?style=for-the-badge&logo=cisco](https://img.shields.io/badge/Domain-Computer%20Networks-blue?style=for-the-badge\&logo=cisco)" />
&#x20; \<img src="[https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success?style=for-the-badge](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Focus-Networking-orange?style=for-the-badge](https://img.shields.io/badge/Focus-Networking-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Protocols-TCP%20%7C%20UDP%20%7C%20HTTP-purple?style=for-the-badge](https://img.shields.io/badge/Protocols-TCP%20%7C%20UDP%20%7C%20HTTP-purple?style=for-the-badge)" />
\</p>

---

## 📌 Table of Contents

1. [Introduction](#-1-introduction)
2. [What is a Client?](#-2-what-is-a-client)
3. [What is a Server?](#-3-what-is-a-server)
4. [Client-Server Architecture](#-4-client-server-architecture)
5. [Understanding Requests and Responses](#-5-understanding-requests-and-responses)
6. [How is a Connection Established?](#-6-how-is-a-connection-established)
7. [DNS - Domain Name System](#-7-dns---domain-name-system)
8. [IP Addresses and Port Numbers](#-8-ip-addresses-and-port-numbers)
9. [TCP - Transmission Control Protocol](#-9-tcp---transmission-control-protocol)
10. [TCP Three-Way Handshake](#-10-tcp-three-way-handshake)
11. [TLS - Transport Layer Security](#-11-tls---transport-layer-security)
12. [HTTP and HTTPS](#-12-http-and-https)
13. [How Data Travels Across the Internet](#-13-how-data-travels-across-the-internet)
14. [What Happens Inside the Server?](#-14-what-happens-inside-the-server)
15. [How Does the Response Reach the Client?](#-15-how-does-the-response-reach-the-client)
16. [TCP vs UDP](#-16-tcp-vs-udp)
17. [HTTP Versions](#-17-http-versions)
18. [TCP Connection Termination](#-18-tcp-connection-termination)
19. [Common Networking Errors](#-19-common-networking-errors)
20. [Practical Implementation](#-20-practical-implementation)
21. [Networking Commands](#-21-networking-commands)
22. [Interview Questions](#-22-interview-questions)
23. [Conclusion](#-23-conclusion)

---

# 🌍 1. Introduction

Whenever you open Google, Instagram, Amazon, or any other website, your computer communicates with another computer over a network.

This communication follows a model called **Client-Server Architecture**.

For example:

- Opening Google requires a request to Google's servers.
- Logging into Instagram requires authentication through backend services.
- Making a payment requires communication with banking/payment servers.
- Fetching patient information requires communication with a hospital backend and database.

The fundamental idea is:

> A client requests a service, and a server processes that request and returns a response.

### 🔄 Basic Communication Flow

```mermaid
flowchart TD
    A["👤 User"] --> B["💻 Client / Browser"]
    B -->|"HTTP Request"| C["🌐 Server"]
    C --> D["⚙️ Process Request"]
    D --> E["🗄️ Database"]
    E --> D
    D -->|"HTTP Response"| B
    B --> F["🖥️ Display Result"]

    style A fill:#dbeafe,color:#111827
    style B fill:#bfdbfe,color:#111827
    style C fill:#bbf7d0,color:#111827
    style E fill:#fde68a,color:#111827
    style F fill:#bbf7d0,color:#111827
```

---

# 💻 2. What is a Client?

A **client** is a device or software application that requests information or services from a server.

In simple words, the client is the requester.

### Examples of Clients

| Client              | Examples                     |
| ------------------- | ---------------------------- |
| Web Browser         | Chrome, Firefox, Safari      |
| Mobile Application  | Instagram, WhatsApp, PhonePe |
| API Client          | Postman, Insomnia            |
| Command Line        | curl, Wget                   |
| Desktop Application | VS Code, Slack               |

### Responsibilities of a Client

- Collect user input.
- Prepare requests.
- Send requests to servers.
- Receive server responses.
- Display information.
- Handle errors.

### Example

When you enter:

```text
https://www.google.com
```

Your browser acts as a client and requests the Google homepage.

---

# 🖥️ 3. What is a Server?

A **server** is a computer or software application that receives client requests, processes them, and returns responses.

In simple words, the server provides services.

### Responsibilities of a Server

1. Listen for incoming connections.
2. Receive client requests.
3. Validate incoming data.
4. Execute business logic.
5. Communicate with databases.
6. Generate responses.
7. Return responses to clients.

### Example: Login Functionality

Suppose a user enters:

```json
{
  "email": "user@gmail.com",
  "password": "password123"
}
```

The server:

1. Receives the login request.
2. Checks whether the email exists.
3. Retrieves the stored password hash.
4. Verifies the submitted password.
5. Generates an authentication token if successful.
6. Returns the response.

---

# 🏗️ 4. Client-Server Architecture

Client-server architecture is a network architecture where clients request services from servers over a network.

### Types of Architecture

**1. Two-Tier Architecture**

```mermaid
flowchart LR
    A["💻 Client"] <-->|"Request / Response"| B["🗄️ Server / Database"]
```

The client communicates directly with the server or data tier.

**2. Three-Tier Architecture**

```mermaid
flowchart TD
    A["🖥️ Presentation Layer<br/>Frontend"] <-->|"HTTP / API"| B["⚙️ Application Layer<br/>Backend"]
    B <-->|"Database Queries"| C["🗄️ Data Layer<br/>Database"]

    style A fill:#bfdbfe,color:#111827
    style B fill:#bbf7d0,color:#111827
    style C fill:#fde68a,color:#111827
```

The three layers are:

| Layer        | Responsibility             |
| ------------ | -------------------------- |
| Presentation | User interface             |
| Application  | Business logic             |
| Data         | Data storage and retrieval |

**3. Multi-Tier Architecture**

Large enterprise applications may contain:

- Frontend
- API Gateway
- Authentication Service
- Backend Services
- Cache
- Message Queue
- Database
- Load Balancer

---

# 📩 5. Understanding Requests and Responses

A request is a message sent by a client asking a server to perform an operation.

A response is the message returned by the server after processing the request.

## HTTP Request Structure

```http
GET /users/101 HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer token123
```

### Components of an HTTP Request

| Component | Purpose                         |
| --------- | ------------------------------- |
| Method    | Defines the operation           |
| URL       | Identifies the resource         |
| Headers   | Provides additional information |
| Body      | Contains request data           |

### HTTP Methods

| Method | Purpose                      |
| ------ | ---------------------------- |
| GET    | Retrieve information         |
| POST   | Create or submit information |
| PUT    | Replace a resource           |
| PATCH  | Partially update a resource  |
| DELETE | Delete a resource            |

### Example POST Request

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
```

Request Body:

```json
{
  "name": "Udit",
  "email": "udit@example.com",
  "role": "Software Engineer"
}
```

## HTTP Response Structure

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Response Body:

```json
{
  "id": 101,
  "name": "Udit",
  "email": "udit@example.com"
}
```

### HTTP Status Codes

| Status | Meaning               |
| ------ | --------------------- |
| 200    | OK                    |
| 201    | Created               |
| 204    | No Content            |
| 301    | Permanent Redirect    |
| 400    | Bad Request           |
| 401    | Unauthorized          |
| 403    | Forbidden             |
| 404    | Not Found             |
| 500    | Internal Server Error |
| 502    | Bad Gateway           |
| 503    | Service Unavailable   |
| 504    | Gateway Timeout       |

---

# 🔌 6. How is a Connection Established?

Consider that you enter:

```text
https://www.google.com
```

into your browser.

What happens behind the scenes?

The browser needs to:

1. Resolve the domain name.
2. Find the destination IP address.
3. Establish network communication.
4. Establish secure communication.
5. Send an HTTP request.
6. Receive an HTTP response.
7. Display the requested content.

### Complete Connection Establishment Flow

```mermaid
flowchart TD
    A["👤 User Enters URL"] --> B["🌐 Browser"]
    B --> C["🔎 DNS Resolution"]
    C --> D["📍 Server IP Address"]
    D --> E["🤝 TCP Three-Way Handshake"]
    E --> F["🔐 TLS Handshake"]
    F --> G["📩 HTTP Request"]
    G --> H["🖥️ Server"]
    H --> I["⚙️ Backend Processing"]
    I --> J["🗄️ Database"]
    J --> I
    I --> K["📤 HTTP Response"]
    K --> L["🌐 Browser"]
    L --> M["✅ Display Result"]

    style A fill:#dbeafe,color:#111827
    style C fill:#fde68a,color:#111827
    style E fill:#bbf7d0,color:#111827
    style F fill:#c4b5fd,color:#111827
    style M fill:#86efac,color:#111827
```

*Note: This is the traditional HTTPS-over-TCP flow. HTTP/3 uses QUIC over UDP instead.*

---

# 🔎 7. DNS - Domain Name System

DNS stands for **Domain Name System**.

It translates human-readable domain names into IP addresses.

For example:

```text
google.com    → IP Address
facebook.com  → IP Address
amazon.com    → IP Address
```

DNS works like the phonebook of the internet.

### Why Do We Need DNS?

Computers use IP addresses to communicate over IP networks.

Remembering IP addresses for every website would be difficult.

DNS makes it possible to use readable domain names.

## DNS Resolution Process

```mermaid
flowchart TD
    A["🌐 Browser Requests google.com"] --> B["Browser DNS Cache"]
    B -->|Not Found| C["Operating System Cache"]
    C -->|Not Found| D["Recursive DNS Resolver"]
    D --> E["Root DNS Server"]
    E --> F[".com TLD Server"]
    F --> G["Authoritative DNS Server"]
    G --> H["📍 IP Address Returned"]
    H --> I["Browser Connects to Server"]

    style A fill:#bfdbfe,color:#111827
    style D fill:#fde68a,color:#111827
    style H fill:#bbf7d0,color:#111827
```

### DNS Resolution Steps

1. Browser checks its DNS cache.
2. Operating system checks its DNS cache.
3. If necessary, a recursive DNS resolver is contacted.
4. The resolver queries root DNS servers.
5. The root server directs it to the appropriate TLD server.
6. The TLD server directs it to the authoritative DNS server.
7. The authoritative server returns the requested DNS record.
8. The resolver returns the result to the client.

**Important:** Caching can eliminate the need for many of these steps.

### Common DNS Records

| Record | Purpose                 |
| ------ | ----------------------- |
| A      | Maps domain to IPv4     |
| AAAA   | Maps domain to IPv6     |
| CNAME  | Domain alias            |
| MX     | Mail server information |
| NS     | Name server             |
| TXT    | Text records            |

---

# 📍 8. IP Addresses and Port Numbers

## What is an IP Address?

An IP address is a logical address assigned to a network interface that enables communication over IP networks.

Think of an IP address as a postal address.

### IPv4

Uses 32 bits.

Example:

```text
192.168.1.10
```

### IPv6

Uses 128 bits.

Example:

```text
2001:db8::1
```

### Public IP vs Private IP

| Public IP                              | Private IP                      |
| -------------------------------------- | ------------------------------- |
| Globally routable                      | Used inside private networks    |
| Used for internet-facing communication | Used in LANs                    |
| Assigned by network providers          | Assigned within a local network |

## What is a Port Number?

A port number identifies a communication endpoint associated with an application or service.

Think of it like this:

- IP Address = Building Address
- Port Number = Apartment Number

### Common Port Numbers

| Port   | Service                 |
| ------ | ----------------------- |
| 20, 21 | FTP                     |
| 22     | SSH                     |
| 25     | SMTP                    |
| 53     | DNS                     |
| 80     | HTTP                    |
| 443    | HTTPS                   |
| 3306   | MySQL                   |
| 5432   | PostgreSQL              |
| 27017  | MongoDB                 |
| 3000   | Common development port |
| 8080   | Alternative HTTP port   |

---

# 🚀 9. TCP - Transmission Control Protocol

TCP is a connection-oriented transport layer protocol.

It provides reliable and ordered delivery of data between applications.

### Main Features

- Connection establishment.
- Sequence numbers.
- Acknowledgements.
- Retransmission.
- Flow control.
- Congestion control.
- Connection termination.

### Why Do We Need TCP?

Suppose a file is divided into four segments:

```text
Segment 1
Segment 2
Segment 3
Segment 4
```

What happens if Segment 3 gets lost?

TCP detects missing data and can arrange retransmission.

It also ensures ordered delivery to the receiving application.

---

# 🤝 10. TCP Three-Way Handshake

The TCP three-way handshake is the process used to establish a TCP connection.

It involves three messages:

1. SYN
2. SYN-ACK
3. ACK

### Step 1: SYN

The client sends a SYN segment.

```text
Client → Server

SYN = 1
Sequence Number = 100
```

Meaning:

"I want to establish a TCP connection."

### Step 2: SYN-ACK

The server responds with SYN-ACK.

```text
Server → Client

SYN = 1
ACK = 1
Sequence Number = 500
Acknowledgment Number = 101
```

Meaning:

"I received your request and am ready to communicate."

### Step 3: ACK

The client sends an acknowledgement.

```text
Client → Server

ACK = 1
Acknowledgment Number = 501
```

Meaning:

"I received your response. The connection is established."

### TCP Three-Way Handshake Diagram

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: SYN (Seq = 100)
    Note over C,S: Client requests connection

    S->>C: SYN-ACK (Seq = 500, Ack = 101)
    Note over C,S: Server accepts request

    C->>S: ACK (Ack = 501)
    Note over C,S: Client acknowledges server

    Note over C,S: ✅ TCP Connection Established
```

### Why Three-Way Handshake?

It allows both sides to:

- Confirm communication is possible.
- Synchronize initial sequence numbers.
- Establish connection state.

---

# 🔐 11. TLS - Transport Layer Security

TLS provides:

- Encryption
- Authentication
- Data integrity

It protects communication between the client and server.

### Why Do We Need TLS?

Suppose you log in to a banking application.

Without encryption, network observers may be able to read sensitive information.

TLS protects the communication.

### TLS Handshake

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: ClientHello
    S->>C: ServerHello
    S->>C: Certificate and authentication proof
    Note over C,S: Certificate verification and key establishment
    C->>S: Finished
    S->>C: Finished
    Note over C,S: 🔐 Secure communication established
    C->>S: Encrypted HTTP Request
    S->>C: Encrypted HTTP Response
```

*Simplified TLS 1.3 handshake. Exact message details depend on the negotiated handshake mode.*

### TCP vs TLS Handshake

| TCP                              | TLS                                                            |
| -------------------------------- | -------------------------------------------------------------- |
| Establishes transport connection | Establishes secure communication                               |
| SYN, SYN-ACK, ACK                | ClientHello, ServerHello, authentication and key establishment |
| Reliable transport               | Encryption and authentication                                  |
| Transport layer                  | Above transport layer                                          |

---

# 🌐 12. HTTP and HTTPS

## HTTP

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and servers.

## HTTPS

HTTPS means HTTP protected by TLS.

### HTTP vs HTTPS

| HTTP                           | HTTPS                         |
| ------------------------------ | ----------------------------- |
| Unencrypted HTTP communication | HTTP secured with TLS         |
| No TLS protection              | Encryption and authentication |
| Commonly port 80               | Commonly port 443             |

### Request Example

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
```

### Response Example

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "users": [
    {
      "id": 1,
      "name": "Udit"
    }
  ]
}
```

---

# 🌍 13. How Data Travels Across the Internet

After the destination IP address is known, the computer sends packets towards the destination.

### Step 1: Routing Decision

The operating system determines whether the destination is on the local network.

If it is outside the local network, the packet is sent towards the default gateway.

### Step 2: ARP / Neighbor Discovery

- ARP resolves local IPv4 addresses to MAC addresses.
- IPv6 Neighbor Discovery performs the corresponding local discovery functions.

### Step 3: Router Forwarding

Routers forward packets towards their destination based on routing tables.

### Step 4: ISP and Internet

Packets travel across interconnected networks.

### Step 5: Destination Network

The packets reach the destination network and are delivered to the appropriate server or network endpoint.

### Packet Travel Diagram

```mermaid
flowchart LR
    A["💻 Laptop"] --> B["📡 Wi-Fi Router"]
    B --> C["🌐 ISP"]
    C --> D["🔀 Internet Routers"]
    D --> E["☁️ Destination Network"]
    E --> F["🖥️ Web Server"]

    style A fill:#bfdbfe,color:#111827
    style F fill:#bbf7d0,color:#111827
```

### Important Networking Concepts

| Concept     | Meaning                      |
| ----------- | ---------------------------- |
| Router      | Forwards IP packets          |
| Switch      | Forwards frames within a LAN |
| MAC Address | Link-layer hardware address  |
| NAT         | Translates network addresses |
| Gateway     | Connects networks            |
| Packet      | Unit of data at the IP layer |

---

# ⚙️ 14. What Happens Inside the Server?

Consider a Node.js + Express backend.

### Step 1: Server Listens on a Port

```javascript
const express = require("express");

const app = express();

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

The application listens for incoming connections on port 3000.

### Step 2: Request Reaches Backend

```http
GET /api/users/101
```

### Step 3: Middleware Execution

Middleware can perform:

- Authentication
- Authorization
- Request validation
- Logging
- Rate limiting

### Step 4: Business Logic

```javascript
app.get("/api/users/:id", async (req, res) => {

    const userId = req.params.id;

    res.status(200).json({
        success: true,
        userId: userId
    });

});
```

### Step 5: Database Interaction

```javascript
const user = await db.query(
    "SELECT * FROM users WHERE id = $1",
    [101]
);
```

### Step 6: Response Generation

```javascript
res.status(200).json({
    success: true,
    data: user.rows[0]
});
```

---

# 📤 15. How Does the Response Reach the Client?

The response travels through the network back to the client.

```mermaid
flowchart TD
    A["🗄️ Database"] --> B["⚙️ Backend Application"]
    B --> C["📤 HTTP Response"]
    C --> D["🔐 TLS Protection"]
    D --> E["📦 TCP Transport"]
    E --> F["🌐 IP Routing"]
    F --> G["💻 Client Browser"]
    G --> H["🖥️ Display Result"]

    style A fill:#fde68a,color:#111827
    style B fill:#bbf7d0,color:#111827
    style H fill:#86efac,color:#111827
```

The browser:

1. Receives network data.
2. Processes the HTTP response.
3. Parses the response content.
4. Executes JavaScript if required.
5. Updates the user interface.

Example:

```javascript
const response = await fetch("/api/users/101");

const data = await response.json();

console.log(data);
```

---

# ⚖️ 16. TCP vs UDP

UDP stands for User Datagram Protocol.

It is a connectionless transport layer protocol.

Unlike TCP, UDP does not establish a connection using the TCP three-way handshake.

| Feature        | TCP                                 | UDP                            |
| -------------- | ----------------------------------- | ------------------------------ |
| Connection     | Connection-oriented                 | Connectionless                 |
| Reliability    | Reliable delivery mechanisms        | No built-in delivery guarantee |
| Ordering       | Ordered byte stream                 | No ordering guarantee          |
| Retransmission | Supported                           | Not built in                   |
| Overhead       | Generally higher                    | Generally lower                |
| Use cases      | HTTPS over HTTP/1.1 and HTTP/2, SSH | DNS, gaming, real-time media   |

### When to Use TCP?

- Web applications using HTTP/1.1 or HTTP/2.
- File transfers.
- SSH.
- Database connections.

### When to Use UDP?

- Online gaming.
- Real-time voice communication.
- DNS queries in many cases.
- QUIC and HTTP/3.

---

# ⚡ 17. HTTP Versions

HTTP has evolved to improve performance and communication efficiency.

| Feature            | HTTP/1.1                  | HTTP/2           | HTTP/3              |
| ------------------ | ------------------------- | ---------------- | ------------------- |
| Transport          | TCP                       | TCP              | QUIC / UDP          |
| Multiplexing       | No                        | Yes              | Yes                 |
| Header compression | No standard HPACK         | HPACK            | QPACK               |
| TLS                | Commonly used             | Commonly used    | TLS 1.3 integrated  |
| Stream handling    | Request/response ordering | Multiple streams | Independent streams |

### HTTP/1.1

Supports persistent connections.

### HTTP/2

Supports multiplexing, allowing multiple streams to share one TCP connection.

### HTTP/3

Uses QUIC over UDP, reducing the impact of packet loss on unrelated streams.

---

# 🔚 18. TCP Connection Termination

After communication is complete, a TCP connection can be terminated.

TCP commonly uses a four-segment FIN/ACK exchange.

### Four-Way Handshake

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: FIN
    S->>C: ACK
    S->>C: FIN
    C->>S: ACK

    Note over C,S: Connection terminated
```

### Steps

1. Client sends FIN.
2. Server sends ACK.
3. Server sends FIN when ready.
4. Client sends ACK.

The connection is then closed after the TCP state transitions complete.

---

# 🚨 19. Common Networking Errors

As a software engineer, understanding errors is as important as understanding communication.

| Error                     | Possible Cause                                       |
| ------------------------- | ---------------------------------------------------- |
| DNS Resolution Failed     | Domain not resolving                                 |
| Connection Refused        | No service listening or connection actively rejected |
| Connection Timed Out      | Server or network not responding                     |
| 400 Bad Request           | Invalid request                                      |
| 401 Unauthorized          | Authentication missing or invalid                    |
| 403 Forbidden             | Insufficient permissions                             |
| 404 Not Found             | Resource not found                                   |
| 500 Internal Server Error | Backend error                                        |
| 502 Bad Gateway           | Invalid upstream response                            |
| 503 Service Unavailable   | Service unavailable                                  |
| 504 Gateway Timeout       | Upstream timeout                                     |

---

# 🧪 20. Practical Implementation

Let's create a simple client-server application using Node.js and Express.

## Project Structure

```text
client-server-demo/
│
├── server.js
├── client.js
├── package.json
└── README.md
```

### Part A: Create the Server

**server.js**

```javascript
const express = require("express");

const app = express();

app.use(express.json());

// GET API
app.get("/api/users", (req, res) => {

    res.status(200).json({
        success: true,
        message: "Request received successfully",
        user: {
            id: 1,
            name: "Udit"
        }
    });

});

// Start Server
app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Install Dependencies

```bash
npm init -y
npm install express
```

### Start Server

```bash
node server.js
```

Expected output:

```text
Server running on port 3000
```

### Part B: Create the Client

**client.js**

```javascript
async function fetchUsers() {

    try {

        const response = await fetch(
            "http://localhost:3000/api/users"
        );

        const data = await response.json();

        console.log("Server Response:", data);

    } catch (error) {

        console.log("Connection Error:", error.message);

    }

}

fetchUsers();
```

### Run Client

```bash
node client.js
```

Expected Output:

```text
Server Response: {
  success: true,
  message: 'Request received successfully',
  user: {
    id: 1,
    name: 'Udit'
  }
}
```

### What Happened?

```mermaid
sequenceDiagram
    participant C as 💻 client.js
    participant S as 🖥️ server.js

    C->>S: GET /api/users
    S->>S: Find Matching Route
    S->>S: Execute Business Logic
    S-->>C: HTTP 200 + JSON
    Note over C,S: Communication Successful
```

**Note:** This example uses localhost, so the client and server run on the same machine. It does not require public DNS or internet routing.

---

# 🛠️ 21. Useful Networking Commands

These commands are useful for developers, backend engineers, and DevOps engineers.

| Command      | Purpose                         |
| ------------ | ------------------------------- |
| `ping`       | Test IP reachability using ICMP |
| `nslookup`   | Check DNS resolution            |
| `dig`        | Inspect DNS records             |
| `curl`       | Send HTTP requests              |
| `traceroute` | Inspect network route           |
| `tracert`    | Windows route tracing           |
| `netstat`    | Inspect network connections     |
| `ss`         | Inspect Linux sockets           |
| `telnet`     | Test TCP connectivity           |
| `ipconfig`   | Windows network configuration   |
| `ip addr`    | Linux IP configuration          |

### Examples

**1. Ping**

```bash
ping google.com
```

**2. DNS Lookup**

```bash
nslookup google.com
```

**3. HTTP Request**

```bash
curl -i https://example.com
```

**4. Trace Route**

```bash
traceroute google.com
```

**5. Check Listening Ports**

```bash
ss -tulnp
```

**6. Check Network Connections**

```bash
netstat -ano
```

---

# 🎯 22. Interview Questions

Prepare these questions for Software Engineer, Backend Developer, and Computer Networks interviews.

1. What is client-server architecture?
2. What is the difference between a client and a server?
3. What happens when you enter a URL in a browser?
4. What is DNS and why do we need it?
5. What is the difference between IPv4 and IPv6?
6. What is the difference between a public IP and a private IP?
7. What is a port number?
8. Why does TCP use a three-way handshake?
9. Explain SYN, SYN-ACK, and ACK.
10. What happens if the SYN packet gets lost?
11. What is the difference between TCP and UDP?
12. What is TLS?
13. What is the difference between HTTP and HTTPS?
14. What is the difference between HTTP/1.1, HTTP/2, and HTTP/3?
15. What is the difference between a router and a switch?
16. What is NAT?
17. What is ARP?
18. What is the difference between 401 and 403?
19. What happens when a server returns HTTP 500?
20. What is the difference between a reverse proxy and a forward proxy?
21. What is load balancing?
22. What is the difference between a persistent and a non-persistent connection?
23. What happens during TCP connection termination?
24. Can HTTP/3 work without TCP?
25. What is the difference between a MAC address and an IP address?

---

# 📚 23. Conclusion

Client-server communication is the foundation of modern web applications.

Whenever a user interacts with an application, multiple networking processes work together to make communication possible.

### Complete Process at a Glance

```text
👤 USER
   |
   v
💻 CLIENT / BROWSER
   |
   v
🔎 DNS RESOLUTION
   |
   v
📍 IP ADDRESS
   |
   v
🤝 TCP CONNECTION
   |
   v
🔐 TLS HANDSHAKE
   |
   v
📩 HTTP REQUEST
   |
   v
🖥️ SERVER
   |
   v
⚙️ BACKEND LOGIC
   |
   v
🗄️ DATABASE
   |
   v
📤 HTTP RESPONSE
   |
   v
💻 CLIENT
   |
   v
✅ RESULT DISPLAYED
```

### Key Concepts to Remember

| Concept  | Main Responsibility                               |
| -------- | ------------------------------------------------- |
| DNS      | Resolves domain names                             |
| IP       | Identifies network interfaces and enables routing |
| Port     | Identifies communication endpoints                |
| TCP      | Reliable, ordered transport                       |
| UDP      | Connectionless datagram transport                 |
| TLS      | Secure communication                              |
| HTTP     | Defines web requests and responses                |
| Backend  | Executes business logic                           |
| Database | Stores and retrieves data                         |

> **Remember:** DNS finds the destination, IP enables routing, TCP or QUIC provides transport, TLS secures communication, HTTP defines the request and response, and the backend processes the application logic.

---

\<p align="center">   \<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00C7FF&center=true&vCenter=true&width=650&lines=Keep+Learning+%F0%9F%9A%80;Understand+the+Fundamentals;Build+Real+World+Projects;Master+Computer+Networks](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=600\&size=20\&pause=1000\&color=00C7FF\&center=true\&vCenter=true\&width=650\&lines=Keep+Learning+%F0%9F%9A%80;Understand+the+Fundamentals;Build+Real+World+Projects;Master+Computer+Networks)!" alt="Keep learning animation" /> \</p>

\<p align="center">   ⭐ If this documentation helped you understand networking, consider giving the repository a star! \</p>
