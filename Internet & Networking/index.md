# INTERNET & NETWORKING

# **How the Internet Works — DNS, TCP/IP, TLS & HTTPS**

*Software Engineering Interview Preparation Guide*

This guide focuses on understanding what happens behind the scenes when a browser loads a website or an application makes an API call.

The original notes have been reorganized to remove repetition, replace image references with Mermaid diagrams, and add important networking, cloud infrastructure, security, debugging and interview concepts.

# **1. The big picture**

When you enter `https://www.example.com/products/123` in a browser, multiple technologies work together to retrieve and display the webpage.

**Find → Connect → Authenticate → Encrypt → Request → Respond → Render**

```mermaid
flowchart TD
    A["Enter URL in browser"] --> B["DNS: Find server IP"]
    B --> C["IP: Route packets"]
    C --> D["TCP: Establish connection"]
    D --> E["TLS: Establish secure session"]
    E --> F["Validate certificate and CA trust"]
    F --> G["Encrypted HTTP request"]
    G --> H["Server processes request"]
    H --> I["Encrypted HTTP response"]
    I --> J["Client decrypts response"]
    J --> K["Browser renders webpage"]
```

| Technology  | Responsibility                                |
| ----------- | --------------------------------------------- |
| DNS         | Find the IP address associated with a domain  |
| IP          | Address and route packets across networks     |
| TCP         | Reliable, ordered data delivery               |
| UDP         | Lightweight datagram delivery                 |
| TLS         | Encryption, authentication and integrity      |
| Certificate | Associate a domain identity with a public key |
| CA          | Establish trust in certificates               |
| HTTP        | Define requests and responses                 |
| HTTPS       | HTTP secured using TLS                        |
| Browser     | Process and render web resources              |

These technologies are not alternatives to each other. Each solves a different problem.

The primary example throughout this guide is HTTPS over TCP using TLS 1.3. HTTP/3, which uses QUIC over UDP, is covered separately.

# **2. Client-server architecture**

- **Client:** An application requesting a resource or service, such as Chrome, React, Postman or another backend service.
- **Server:** An application that receives requests, processes them and returns responses.
- **Internet:** The underlying interconnected network infrastructure.
- **Web:** A service built on top of the internet, primarily using HTTP.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Database

    C->>S: GET /products/123
    S->>D: Retrieve product
    D-->>S: Product data
    S-->>C: 200 OK + JSON
```

Request:

```
GET /products/123 HTTP/1.1
Host: api.example.com
Accept: application/json
```

Response:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 123,
  "name": "Laptop",
  "price": 999
}
```

In JavaScript, this entire interaction is abstracted behind:

```
const response = await fetch(
  "https://api.example.com/products/123"
);

const product = await response.json();
```

Before sending this request, the client may need to perform DNS resolution, establish a transport connection and negotiate TLS.

# **3. IP addresses, ports and NAT**

## **3.1 IP address**

An Internet Protocol address is a logical address assigned to a network interface that allows packets to be routed toward a destination.

| Feature       | IPv4           | IPv6                     |
| ------------- | -------------- | ------------------------ |
| Size          | 32 bits        | 128 bits                 |
| Example       | `192.168.1.10` | `2001:db8::1`            |
| Address space | 4.3 billion    | Approximately 3.4 × 10³⁸ |

### **Public vs private IP addresses**

| Public IP                            | Private IP                             |
| ------------------------------------ | -------------------------------------- |
| Routable across the public internet  | Used within private networks           |
| Assigned by an ISP or cloud provider | Assigned within a local network or VPC |
| Example: public-facing load balancer | Example: internal application server   |

Common private IPv4 ranges:

```
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

## **3.2 NAT — Network Address Translation**

Your laptop usually has a private IP address. Your home router commonly translates outgoing IPv4 connections to a public IP address.

```mermaid
flowchart LR
    A["Laptop: 192.168.1.10"] --> R["Router / NAT"]
    B["Phone: 192.168.1.11"] --> R
    C["Tablet: 192.168.1.12"] --> R
    R --> P["Public IP"]
    P --> I["Internet"]
    I --> S["Web server"]
```

NAT commonly uses port mappings to determine which internal device should receive the returning traffic. Multiple devices can therefore share one public IPv4 address.

## **3.3 Ports**

An IP address identifies a network destination. A port identifies a transport endpoint associated with an application or service.

| Service    | Default port |
| ---------- | ------------ |
| HTTP       | 80           |
| HTTPS      | 443          |
| DNS        | 53           |
| SSH        | 22           |
| PostgreSQL | 5432         |
| Redis      | 6379         |

Example TCP connection:

```
Client: 192.168.1.10:53124
Server: 203.0.113.10:443
```

The client typically uses an automatically assigned **ephemeral port**, while the server listens on a known port.

A TCP connection is identified by its four-tuple:

```
Source IP + Source Port +
Destination IP + Destination Port
```

When the transport protocol is included, this is commonly called a five-tuple.

**Interview question: Can multiple clients connect to the same server IP and port?**

Yes. Their connections are distinguished by their source IP addresses and source ports.

# **4. DNS — Domain Name System**

DNS is a distributed, hierarchical naming system that translates domain names into records, including IP addresses.

```
www.example.com → 203.0.113.10
```

DNS solves the problem of **where to send the request**, not how to deliver it.

## **4.1 DNS resolution flow**

```mermaid
sequenceDiagram
    participant B as Browser
    participant O as OS
    participant R as Recursive Resolver
    participant Root as Root DNS
    participant T as .com TLD
    participant A as Authoritative DNS

    B->>B: Check browser cache
    B->>O: Resolve example.com
    O->>O: Check local cache
    O->>R: Resolve example.com
    alt Resolver cache hit
        R-->>O: Cached IP address
    else Cache miss
        R->>Root: Where is .com?
        Root-->>R: .com nameservers
        R->>T: Where is example.com?
        T-->>R: Authoritative nameservers
        R->>A: IP for example.com?
        A-->>R: 203.0.113.10 + TTL
        R-->>O: IP address
    end
    O-->>B: IP address
    B->>B: Initiate connection
```

## **4.2 DNS hierarchy**

```mermaid
flowchart TD
    A["Root DNS (.)"] --> B[".com TLD"]
    A --> C[".org TLD"]
    A --> D[".net TLD"]
    B --> E["example.com"]
    B --> F["google.com"]
    E --> G["www.example.com"]
    E --> H["api.example.com"]
```

| Component                | Responsibility                               |
| ------------------------ | -------------------------------------------- |
| Domain registrar         | Registers ownership of domain names          |
| Recursive resolver       | Resolves DNS queries on behalf of clients    |
| Root nameserver          | Directs resolvers to TLD nameservers         |
| TLD nameserver           | Identifies authoritative nameservers         |
| Authoritative nameserver | Provides the domain's configured DNS records |

A registrar, DNS hosting provider and application hosting provider can all be different companies.

## **4.3 Important DNS records**

| Record | Purpose                                  | Example                  |
| ------ | ---------------------------------------- | ------------------------ |
| A      | Domain to IPv4                           | `203.0.113.10`           |
| AAAA   | Domain to IPv6                           | `2001:db8::1`            |
| CNAME  | Alias to another hostname                | `cdn.example.com`        |
| MX     | Mail servers                             | `mail.example.com`       |
| NS     | Authoritative nameservers                | `ns1.example.com`        |
| TXT    | Verification and configuration           | SPF, domain verification |
| SOA    | DNS zone information                     | Zone serial number       |
| PTR    | Reverse DNS lookup                       | IP to hostname           |
| CAA    | Restricts authorized certificate issuers | Let's Encrypt            |
| HTTPS  | Advertises HTTPS service parameters      | HTTP/3 support           |

## **4.4 DNS caching and TTL**

TTL (Time to Live) specifies how long a DNS record may normally be cached.

```mermaid
flowchart TD
    A["DNS lookup"] --> B{"Cached record available?"}
    B -->|Yes| C{"TTL expired?"}
    C -->|No| D["Return cached IP"]
    C -->|Yes| E["Perform fresh DNS lookup"]
    B -->|No| E
    E --> F["Cache new record with TTL"]
    F --> G["Return IP"]
```

For example:

```
example.com    300    IN    A    203.0.113.10
```

The TTL is 300 seconds, or five minutes.

**Why caching matters:**

- Reduces DNS latency.
- Reduces load on DNS infrastructure.
- Can temporarily cause clients to use an outdated IP address following a DNS change.
- Negative responses such as NXDOMAIN can also be cached.

## **4.5 DNS interview questions**

| Question                                   | Answer                                                                                     |
| ------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Does DNS use TCP or UDP?                   | Traditionally UDP port 53, with TCP also supported.                                        |
| What is DoH?                               | DNS over HTTPS, generally port 443.                                                        |
| What is DoT?                               | DNS over TLS, generally port 853.                                                          |
| Can one domain have multiple IPs?          | Yes, for redundancy, distribution and load balancing.                                      |
| Can multiple domains share one IP?         | Yes, using HTTP Host headers and TLS SNI.                                                  |
| Does DNS know whether a server is healthy? | Ordinary DNS does not. Managed DNS services can integrate health checks.                   |
| Is DNS required for every HTTP request?    | No. DNS caching and connection reuse often eliminate it.                                   |
| What is DNSSEC?                            | Cryptographic authentication and integrity protection for DNS records, not DNS encryption. |

# **5. TCP/IP and OSI networking models**

Networking is organized into layers. Each layer provides a specific capability to the layer above it.

**OSI model**

7\. Application

6\. Presentation

5\. Session

4\. Transport

3\. Network

2\. Data Link

1\. Physical

**TCP/IP model**

**Application**

HTTP, DNS, TLS

Transport — TCP, UDP

Internet — IP, ICMP

**Network Access**

Ethernet, Wi-Fi

Conceptual mapping. TLS does not fit exactly into a single OSI layer.

## **5.1 HTTPS protocol stack**

```mermaid
flowchart TD
    A["HTTP: Create request"]
    B["TLS: Encrypt request"]
    C["TCP: Reliable delivery"]
    D["IP: Address and route"]
    E["Ethernet / Wi-Fi: Local delivery"]

    A --> B --> C --> D --> E
```

| Layer       | Responsibility                   | Data unit          |
| ----------- | -------------------------------- | ------------------ |
| Application | Requests and responses           | Message            |
| TLS         | Cryptographic protection         | Record             |
| Transport   | Process-to-process communication | Segment / Datagram |
| Internet    | Routing between networks         | Packet             |
| Data link   | Local network delivery           | Frame              |
| Physical    | Signal transmission              | Bits               |

**Important:** TLS sits between HTTP and TCP in traditional HTTPS connections. HTTP/3 uses a different stack.

## **5.2 Encapsulation and decapsulation**

Each layer adds its own control information before transmission. The receiver processes those layers in reverse order.


Simplified representation. Actual TLS record, TCP segment and IP packet boundaries do not necessarily align.

```mermaid
flowchart LR
    subgraph Client
        A["HTTP"] --> B["TLS"]
        B --> C["TCP"]
        C --> D["IP"]
    end
    D --> N["Network"]
    subgraph Server
        E["IP"] --> F["TCP"]
        F --> G["TLS"]
        G --> H["HTTP"]
    end
    N --> E
```

# **6. How packets travel across the internet**

The internet is a **packet-switched network**. Large amounts of data are divided into smaller units rather than being transmitted as one giant packet.

```mermaid
flowchart LR
    A["Laptop"] --> B["Home router"]
    B --> C["ISP"]
    C --> D["Internet routers"]
    D --> E["Cloud network"]
    E --> F["Load balancer"]
    F --> G["Application server"]
```


## **6.2 MAC address vs IP address**

| MAC address                               | IP address                                                     |
| ----------------------------------------- | -------------------------------------------------------------- |
| Used for local-link delivery              | Used for network addressing and routing                        |
| Data link layer                           | Internet layer                                                 |
| Associated with a network interface       | Logically assigned to an interface                             |
| Frame addresses change across routed hops | Packet addresses generally remain consistent unless translated |

Your laptop does not need to know the remote server's MAC address. It typically needs the MAC address of its local next hop, such as the default gateway.

## **6.3 Packet loss**

IP provides **best-effort delivery**. Packets can be lost, duplicated, corrupted or arrive out of order.

IP does not guarantee successful delivery. TCP provides the reliability mechanisms needed by many applications.

**Additional interview concept — MTU and MSS:**

- MTU: Maximum IP packet size that can be carried over a link without fragmentation, commonly 1500 bytes on Ethernet.
- MSS: Maximum TCP payload size in a segment.
- Path MTU discovery helps endpoints avoid sending packets that are too large for the network path.

# **7. TCP — Transmission Control Protocol**

TCP provides a reliable, ordered, bidirectional byte stream between applications.

Its responsibilities include acknowledgments, retransmission, ordering, error detection, flow control and congestion control.

## **7.1 TCP three-way handshake**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: SYN, Seq = 100
    Note over C: Request connection
    S-->>C: SYN-ACK, Seq = 500, Ack = 101
    Note over S: Accept and acknowledge
    C->>S: ACK, Ack = 501
    Note over C,S: TCP connection established
    C->>S: Application data or TLS handshake
```

| Step    | Responsibility                                               |
| ------- | ------------------------------------------------------------ |
| SYN     | Client sends its initial sequence number                     |
| SYN-ACK | Server acknowledges the client and sends its sequence number |
| ACK     | Client acknowledges the server                               |

The handshake establishes that both endpoints can communicate and synchronizes initial sequence numbers.

**TCP does not encrypt data or authenticate a domain.** That is handled by TLS.

## **7.2 How TCP handles packet loss**

```mermaid
sequenceDiagram
    participant C as Sender
    participant S as Receiver

    C->>S: Segment 1
    S-->>C: ACK
    C->>S: Segment 2
    S-->>C: ACK
    C-xS: Segment 3 lost
    C->>S: Segment 4
    Note over S: Buffer out-of-order data
    S-->>C: Duplicate ACK for missing bytes
    Note over C: Detect loss using ACKs or timeout
    C->>S: Retransmit segment 3
    S-->>C: Cumulative ACK
    Note over S: Deliver ordered bytes to application
```

TCP sequence numbers track bytes, not packet numbers. The segment numbers above are simplified for understanding.

## **7.3 Flow control vs congestion control**

| Flow control                           | Congestion control                          |
| -------------------------------------- | ------------------------------------------- |
| Protects the receiver                  | Protects the network                        |
| Prevents overwhelming receiver buffers | Prevents excessive network congestion       |
| Uses receiver-advertised window        | Uses congestion window and network feedback |

## **7.4 TCP connection termination**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: FIN
    S-->>C: ACK
    S->>C: FIN
    C-->>S: ACK
    Note over C,S: Graceful connection closure
```

TCP supports half-closed connections because each communication direction can be closed independently.

An RST (reset) terminates a connection abruptly. TIME_WAIT helps prevent delayed segments from interfering with future connections.

## **7.5 TCP vs UDP**

| Feature           | TCP                   | UDP                        |
| ----------------- | --------------------- | -------------------------- |
| Connection setup  | Required              | Not required by UDP itself |
| Reliable delivery | Built in              | Not built in               |
| Ordered delivery  | Yes                   | Not guaranteed             |
| Retransmission    | Built in              | Application responsibility |
| Flow control      | Built in              | Not built in               |
| Data model        | Byte stream           | Datagrams                  |
| Header overhead   | Higher                | Lower                      |
| Examples          | HTTPS, SSH, databases | DNS, gaming, QUIC          |

UDP does not mean communication must be unreliable. QUIC implements reliable transport functionality on top of UDP.

# **8. Cryptography fundamentals**

Understanding TLS requires understanding four concepts: symmetric encryption, asymmetric cryptography, hashing and digital signatures.

## **8.1 Symmetric encryption**

The same secret key is used to encrypt and decrypt data.

```mermaid
flowchart LR
    A["Plaintext"] --> B["Encrypt using secret key"]
    K["Shared secret key"] --> B
    B --> C["Ciphertext"]
    C --> D["Decrypt using secret key"]
    K --> D
    D --> E["Original plaintext"]
```

Examples: AES-GCM and ChaCha20-Poly1305.

Symmetric encryption is fast and suitable for protecting large amounts of application data. The challenge is establishing shared secret keys securely.

## **8.2 Asymmetric cryptography**

Uses a mathematically related public and private key pair.

| Public key                           | Private key                          |
| ------------------------------------ | ------------------------------------ |
| Can be shared publicly               | Must remain secret                   |
| Can verify digital signatures        | Can create digital signatures        |
| Can encrypt with suitable algorithms | Can decrypt with suitable algorithms |

A conceptual public-key encryption example, applicable to suitable encryption algorithms:

```mermaid
flowchart LR
    A["Client plaintext"] --> B["Encrypt with server public key"]
    B --> C["Ciphertext"]
    C --> D["Decrypt with server private key"]
    D --> E["Server plaintext"]
```

**Important interview distinction:** Modern TLS 1.3 does not use the server's certificate public key to encrypt every HTTP request. It generally uses authenticated ephemeral key agreement to derive symmetric traffic keys.

## **8.3 Hashing**

Hashing converts input data into a fixed-length digest.

```mermaid
flowchart LR
    A["Original data"] --> B["SHA-256"]
    B --> C["Fixed-length digest"]
    D["Modified data"] --> E["SHA-256"]
    E --> F["Different digest"]
```

Hashing is not encryption. It is not designed to be reversible.

Common uses include integrity verification, digital signatures and content identification. Password storage requires specialized password-hashing algorithms such as Argon2id or bcrypt rather than plain SHA-256.

## **8.4 Digital signatures**

Digital signatures provide authenticity and integrity verification.

```mermaid
flowchart TD
    A["Original data"] --> B["Create digest"]
    B --> C["Sign using private key"]
    C --> D["Digital signature"]
    A --> E["Send data and signature"]
    D --> E
    E --> F["Receiver verifies using public key"]
    F --> G{"Signature valid?"}
    G -->|Yes| H["Authenticity and integrity verified"]
    G -->|No| I["Reject"]
```

A digital signature does not hide the original data. It proves that the signature was created using the corresponding private key and that the signed data has not been altered.

## **8.5 Cryptography comparison**

| Operation         | Purpose                    | Reversible?                     |
| ----------------- | -------------------------- | ------------------------------- |
| Encryption        | Confidentiality            | Yes, with appropriate key       |
| Hashing           | Data fingerprint           | Not designed to be              |
| Digital signature | Authenticity and integrity | Verified, not decrypted as data |
| Encoding          | Representation             | Yes, without secret key         |
| Key agreement     | Establish shared secrets   | Not an encryption operation     |

Base64 is encoding, not encryption.

# **9. TLS certificates and Certificate Authorities**

## **9.1 What is an SSL certificate?**

An SSL certificate, more accurately called a **TLS or X.509 certificate**, is a digitally signed document associating an identity with a public key.

SSL is obsolete. Modern HTTPS uses TLS.

A certificate typically contains:

| Field                           | Example                            |
| ------------------------------- | ---------------------------------- |
| Subject                         | `example.com`                      |
| Subject Alternative Names (SAN) | `example.com`, `www.example.com`   |
| Issuer                          | Intermediate CA                    |
| Validity period                 | Start and expiration dates         |
| Public key                      | ECDSA or RSA public key            |
| Signature algorithm             | ECDSA with SHA-256                 |
| Key usage                       | Permitted cryptographic operations |
| CA signature                    | Issuer's digital signature         |

A certificate contains the public key, not the private key.

## **9.2 How a server obtains a certificate**

```mermaid
sequenceDiagram
    participant S as Website owner
    participant CA as Certificate Authority
    participant DNS as DNS or Web Server

    S->>S: Generate public and private key
    S->>CA: Certificate Signing Request
    CA->>DNS: Validate domain control
    DNS-->>CA: Validation proof
    CA->>CA: Sign certificate using CA private key
    CA-->>S: Certificate and intermediate chain
    S->>S: Configure HTTPS endpoint
    Note over S: Server private key remains protected
```

The CA verifies domain control through approved methods, such as a DNS TXT record or an HTTP challenge.

Examples of CAs include Let's Encrypt, DigiCert, GlobalSign and Sectigo.

ACME is a protocol used to automate certificate issuance and renewal.

## **9.3 Certificate chain of trust**

**Root Certificate Authority**

Trusted by the browser or OS trust store

Signs intermediate certificate

**Intermediate Certificate Authority**

Authorized to issue certificates

Signs website certificate

**Leaf certificate — example.com**

Contains the website's public key and identity

```mermaid
flowchart BT
    L["Website certificate"] -->|"Verify with intermediate public key"| I["Intermediate certificate"]
    I -->|"Verify with root public key"| R["Root certificate"]
    R --> T["Browser trusted root store"]
```

A root CA is trusted because its certificate is installed as a trusted anchor, not simply because it is self-signed.

The server typically sends its leaf certificate and required intermediate certificates. The root certificate is normally already available in the client's trust store.

## **9.4 How browsers validate certificates**

```mermaid
flowchart TD
    A["Receive server certificate chain"] --> B{"Hostname matches SAN?"}
    B -->|Yes| C{"Certificate within validity period?"}
    C -->|Yes| D{"Certificate signatures valid?"}
    D -->|Yes| E{"Chain reaches trusted root?"}
    E -->|Yes| F{"Usage and security policies valid?"}
    F -->|Yes| G{"Server proves private key possession?"}
    G -->|Yes| H["Trust authenticated server"]
    B -->|No| X["Reject or security warning"]
    C -->|No| X
    D -->|No| X
    E -->|No| X
    F -->|No| X
    G -->|No| X
```

The browser also applies applicable revocation and Certificate Transparency policies.

## **9.5 CA interview questions**

**Does the browser contact the CA on every request?**

No. Certificate signatures and trust chains are generally validated locally. Additional requests may sometimes be needed for certificate status or missing chain information.

**Does the CA have the website's private key?**

Not in the normal certificate issuance process. The CA needs the public key and identity validation.

**What if a hacker copies a website's certificate?**

A certificate is public information. Without the corresponding private key, the attacker cannot normally prove possession of the authenticated identity.

**What is a self-signed certificate?**

A certificate signed using its own corresponding private key. It is not automatically trusted by browsers unless explicitly configured as trusted.

**What is a wildcard certificate?**

A certificate for `*.example.com` can cover `api.example.com` and `www.example.com`, but not normally `example.com` or `v1.api.example.com`.

**What is certificate revocation?**

Invalidating a certificate before its expiration, typically due to private-key compromise or incorrect issuance. CRLs and OCSP are mechanisms associated with certificate status checking.

# **10. TLS — Transport Layer Security**

TLS provides three major security guarantees:

**Confidentiality**

Prevent unauthorized reading

**Integrity**

Detect unauthorized changes

**Authentication**

Verify endpoint identity

## **10.1 TLS 1.3 handshake**

This is one of the most important networking interview topics.

```mermaid
sequenceDiagram
    participant C as Browser / Client
    participant S as TLS Server

    Note over C,S: TCP connection established

    C->>S: ClientHello
    Note over C,S: TLS versions, cipher suites, key share, SNI, ALPN

    S-->>C: ServerHello
    Note over C,S: Selected parameters and server key share

    C->>C: Derive shared secret
    S->>S: Derive shared secret

    Note over C,S: Handshake encryption keys derived

    S-->>C: EncryptedExtensions
    S-->>C: Certificate chain
    S-->>C: CertificateVerify signature
    S-->>C: Finished

    C->>C: Validate certificate chain
    C->>C: Verify server signature
    C->>C: Verify Finished

    C->>S: Finished

    Note over C,S: Secure application communication

    C->>S: Encrypted HTTP request
    S-->>C: Encrypted HTTP response
```

### **Step-by-step breakdown**

| Step              | What happens                                                                         |
| ----------------- | ------------------------------------------------------------------------------------ |
| ClientHello       | Client advertises supported versions, algorithms, key share and protocol preferences |
| ServerHello       | Server selects parameters and returns its key share                                  |
| Key agreement     | Both derive the same shared secret independently                                     |
| Key derivation    | TLS derives handshake and application traffic keys                                   |
| Certificate       | Server provides its certificate chain                                                |
| CertificateVerify | Server signs the handshake transcript to prove private-key possession                |
| Finished          | Parties verify handshake integrity and derived secrets                               |
| Application data  | HTTP communication uses symmetric authenticated encryption                           |

In TLS 1.3, most handshake messages after ServerHello are encrypted using handshake traffic keys.

The shared secret and traffic keys are never directly transmitted over the network.

## **10.2 How both sides generate the same secret**

TLS commonly uses ephemeral elliptic-curve Diffie–Hellman (ECDHE).

```mermaid
flowchart TD
    subgraph Client
        A["Client ephemeral private key"]
        B["Client public key share"]
        A --> B
    end
    subgraph Server
        C["Server ephemeral private key"]
        D["Server public key share"]
        C --> D
    end
    A --> E["Client calculates shared secret"]
    D --> E
    C --> F["Server calculates shared secret"]
    B --> F
    E --> G["Identical shared secret"]
    F --> G
    G --> H["Derive traffic keys using HKDF"]
```



## **10.3 How HTTP requests are encrypted and decrypted**

```mermaid
flowchart TD
    subgraph Client
        A["HTTP request plaintext"]
        A --> B["Encrypt using client traffic key"]
    end
    B --> C["Encrypted TLS records over network"]
    subgraph Server
        C --> D["Decrypt and verify using client traffic key"]
        D --> E["Original HTTP request"]
        E --> F["Application processes request"]
        F --> G["HTTP response plaintext"]
        G --> H["Encrypt using server traffic key"]
    end
    H --> I["Encrypted TLS records over network"]
    I --> J["Client decrypts using server traffic key"]
    J --> K["Original HTTP response"]
```

TLS derives different traffic keys for each communication direction:

```
Client → Server : Client application traffic key
Server → Client : Server application traffic key
```

Both endpoints derive the appropriate keys. Authenticated encryption protects confidentiality and detects tampering.

## **10.4 Why TLS uses both asymmetric and symmetric cryptography**

| Operation                       | Technology                         |
| ------------------------------- | ---------------------------------- |
| Authenticate server             | Certificate and digital signature  |
| Establish shared secret         | ECDHE key agreement                |
| Derive traffic keys             | HKDF                               |
| Encrypt HTTP data               | Symmetric authenticated encryption |
| Verify encrypted data integrity | AEAD authentication tags           |

Asymmetric cryptography helps establish authenticated communication. Symmetric cryptography efficiently protects the actual application data.

## **10.5 Important TLS concepts**

| Concept            | Meaning                                                                                                         |
| ------------------ | --------------------------------------------------------------------------------------------------------------- |
| SNI                | Tells the TLS endpoint which hostname the client wants                                                          |
| ALPN               | Negotiates application protocols such as HTTP/2                                                                 |
| Cipher suite       | Defines cryptographic algorithms used by TLS                                                                    |
| Forward secrecy    | Later compromise of a long-term private key does not normally expose previously recorded ephemeral-key sessions |
| Session resumption | Reuses prior security context to reduce handshake overhead                                                      |
| 0-RTT              | Allows certain resumed sessions to send early data, with replay risks                                           |
| mTLS               | Both client and server authenticate using certificates                                                          |
| TLS termination    | An intermediary decrypts TLS traffic before forwarding the request                                              |
| ECH                | Encrypts sensitive inner ClientHello information, including the real hostname                                   |

# **11. HTTP vs HTTPS**

HTTPS is HTTP communication secured by TLS.

```mermaid
flowchart TD
    subgraph HTTP
        A["Client"] -->|"Readable HTTP request"| B["Network"]
        B --> C["Server"]
    end
    subgraph HTTPS
        D["Client"] -->|"Encrypt"| E["Ciphertext"]
        E --> F["Network"]
        F --> G["Server decrypts"]
    end
```

| Feature               | HTTP                | HTTPS                |
| --------------------- | ------------------- | -------------------- |
| Default port          | 80                  | 443                  |
| Encryption            | No                  | Yes                  |
| Integrity protection  | No                  | Yes                  |
| Server authentication | Not built in        | Yes                  |
| HTTP headers and body | Readable in transit | Encrypted in transit |
| URL scheme            | `http://`           | `https://`           |

## **11.1 What HTTPS hides and exposes**

| Encrypted by HTTPS          | Potentially observable               |
| --------------------------- | ------------------------------------ |
| URL path                    | Source IP address                    |
| Query parameters            | Destination IP address               |
| HTTP headers                | Port numbers                         |
| Cookies                     | Packet sizes                         |
| Authorization tokens        | Traffic timing                       |
| Request and response bodies | Hostname through DNS or ordinary SNI |

HTTPS protects communication in transit. It does not prevent the receiving server, TLS-terminating proxy or browser from reading the decrypted data.

Avoid putting sensitive credentials in URLs because browser history, application logs and analytics may still capture them.

## **11.2 Man-in-the-middle attack**

```mermaid
flowchart TD
    A["Client requests example.com"] --> B["Attacker intercepts connection"]
    B --> C["Attacker presents fake certificate"]
    C --> D["Browser validates certificate"]
    D --> E{"Trusted chain and hostname valid?"}
    E -->|No| F["Connection rejected"]
    E -->|Yes| G["Continue authenticated handshake"]
```

HTTPS prevents ordinary network attackers from impersonating a server when certificate validation is properly enforced.

It does not protect against every security threat, including compromised trusted endpoints, malicious websites, XSS or stolen credentials.

**HSTS (HTTP Strict Transport Security)** instructs browsers to use HTTPS for a domain and helps prevent downgrade attacks.

# **12. HTTP fundamentals for interviews**

## **12.1 HTTP methods**

| Method  | Purpose                         | Safe | Idempotent     |
| ------- | ------------------------------- | ---- | -------------- |
| GET     | Retrieve resource               | Yes  | Yes            |
| HEAD    | Retrieve headers                | Yes  | Yes            |
| POST    | Submit data or create resource  | No   | Not guaranteed |
| PUT     | Replace resource representation | No   | Yes            |
| PATCH   | Partially modify resource       | No   | Not guaranteed |
| DELETE  | Remove resource                 | No   | Yes            |
| OPTIONS | Discover communication options  | Yes  | Yes            |

Idempotent means repeating the same operation has the same intended effect as performing it once, not necessarily that every response is identical.

## **12.2 Important HTTP status codes**

| Code | Meaning                              |
| ---- | ------------------------------------ |
| 200  | OK                                   |
| 201  | Created                              |
| 204  | No Content                           |
| 301  | Permanent redirect                   |
| 302  | Temporary redirect                   |
| 304  | Not Modified                         |
| 307  | Temporary redirect preserving method |
| 308  | Permanent redirect preserving method |
| 400  | Bad Request                          |
| 401  | Authentication required or invalid   |
| 403  | Forbidden                            |
| 404  | Not Found                            |
| 429  | Too Many Requests                    |
| 500  | Internal Server Error                |
| 502  | Bad Gateway                          |
| 503  | Service Unavailable                  |
| 504  | Gateway Timeout                      |

## **12.3 HTTP caching**

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Server

    C->>S: GET /app.js
    S-->>C: 200 OK + ETag + Cache-Control
    Note over C: Cache resource

    C->>S: GET /app.js with If-None-Match
    alt Resource unchanged
        S-->>C: 304 Not Modified
        Note over C: Use cached content
    else Resource changed
        S-->>C: 200 OK + New content
    end
```

Important headers:

| Header           | Purpose                                      |
| ---------------- | -------------------------------------------- |
| Cache-Control    | Controls freshness and caching behavior      |
| ETag             | Identifies a version of a resource           |
| If-None-Match    | Performs conditional validation              |
| Last-Modified    | Indicates resource modification time         |
| Content-Encoding | Indicates compression such as gzip or Brotli |

## **12.4 Same-origin policy and CORS**

An origin is defined by the combination of scheme, hostname and port.

```
https://example.com:443
```

CORS is a browser-enforced mechanism allowing servers to authorize cross-origin access.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API Server

    Note over B,A: Cross-origin request requiring preflight
    B->>A: OPTIONS preflight
    A-->>B: Access-Control-Allow-Origin and permitted methods
    alt Origin and request permitted
        B->>A: Actual API request
        A-->>B: Response with CORS headers
        Note over B: Expose allowed response to JavaScript
    else Not permitted
        Note over B: Block actual request or response access
    end
```

Not every cross-origin request requires a preflight.

**CORS is not authentication, encryption or a firewall.** Postman, curl and backend HTTP clients generally do not enforce browser CORS restrictions.

# **13. Complete end-to-end HTTPS request**

Suppose you enter:

```
https://www.example.com/products/123
```

| URL component | Value             |
| ------------- | ----------------- |
| Scheme        | `https`           |
| Hostname      | `www.example.com` |
| Default port  | `443`             |
| Path          | `/products/123`   |

## **Master sequence diagram**

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS Resolver
    participant N as Network
    participant L as Load Balancer / TLS Endpoint
    participant S as Application Server
    participant DB as Database

    B->>B: Parse URL and check caches
    B->>D: Resolve www.example.com
    D-->>B: IP address

    Note over B,N: ARP or NDP if needed
    Note over N,L: IP routing forwards packets

    B->>L: TCP SYN
    L-->>B: TCP SYN-ACK
    B->>L: TCP ACK

    B->>L: TLS ClientHello
    L-->>B: ServerHello
    Note over B,L: Derive handshake keys

    L-->>B: Encrypted certificate chain and signature
    L-->>B: Finished
    B->>B: Validate certificate and trusted CA chain
    B->>L: Finished

    Note over B,L: TLS application traffic keys ready

    B->>L: Encrypted GET /products/123
    L->>L: Decrypt and inspect HTTP request

    L->>S: Forward request
    S->>DB: Retrieve product
    DB-->>S: Product data
    S-->>L: HTTP response

    L->>L: Encrypt response
    L-->>B: Encrypted HTTP response
    B->>B: Reassemble, decrypt and verify
    B->>B: Parse and render response
```

This represents a fresh TCP connection with a full TLS 1.3 handshake. Existing connections, caches and session resumption can eliminate several steps.

## **13.1 Real-world production architecture**

```mermaid
flowchart TD
    B["Browser"] -.->|"DNS lookup"| DNS["DNS provider"]
    DNS -.->|"Endpoint address"| B
    B -->|"HTTPS"| CDN["CDN / Edge / WAF"]
    CDN --> C{"Cache hit?"}
    C -->|Yes| R["Return cached response"]
    C -->|No| LB["Load balancer"]
    LB --> A1["Application instance 1"]
    LB --> A2["Application instance 2"]
    LB --> A3["Application instance 3"]
    A1 --> S["Backend services"]
    A2 --> S
    A3 --> S
    S --> DB["Database"]
    S --> RC["Redis cache"]
```

| Component          | Responsibility                                          |
| ------------------ | ------------------------------------------------------- |
| DNS                | Direct clients to the public endpoint                   |
| CDN                | Cache content geographically closer to users            |
| WAF                | Filter malicious application-layer requests             |
| Load balancer      | Distribute traffic across healthy instances             |
| API gateway        | Routing, authentication, rate limiting and API policies |
| Application server | Execute business logic                                  |
| Redis              | Fast caching and temporary data storage                 |
| Database           | Persistent data storage                                 |

DNS is involved in discovering endpoints. It is not normally an intermediary through which HTTP request traffic flows.

## **13.2 Where does TLS terminate?**

```mermaid
flowchart LR
    A["Browser"] -->|"TLS session 1"| B["Load balancer"]
    B -->|"TLS session 2"| C["Backend server"]
    C -->|"Optional TLS session 3"| D["Internal service"]
```

The load balancer decrypts the first connection and can establish a separate encrypted connection to the backend.

This is commonly called TLS termination with re-encryption.

With TLS passthrough, an intermediary forwards encrypted traffic without terminating the application's TLS session.

# **14. How the browser renders a webpage**

Receiving HTML is only the beginning.

```mermaid
flowchart TD
    A["Receive HTML"] --> B["Parse HTML"]
    B --> C["Build DOM"]
    B --> D["Discover CSS and JS resources"]
    D --> E["Download CSS"]
    D --> F["Download JavaScript"]
    E --> G["Build CSSOM"]
    F --> H["Execute JavaScript"]
    H --> C
    C --> I["Render tree"]
    G --> I
    I --> J["Layout"]
    J --> K["Paint"]
    K --> L["Composite"]
    L --> M["Display webpage"]
```

| Stage       | Responsibility                            |
| ----------- | ----------------------------------------- |
| DOM         | Represents document structure             |
| CSSOM       | Represents parsed styles                  |
| Render tree | Determines renderable elements and styles |
| Layout      | Calculates positions and dimensions       |
| Paint       | Produces visual drawing instructions      |
| Compositing | Combines layers for display               |

For a React application, JavaScript may initiate additional API requests, update the application state and trigger rendering changes.

Additional frontend interview concepts:

- `async` scripts execute when ready without preserving normal execution order.
- `defer` scripts execute after HTML parsing and preserve document order for classic deferred scripts.
- SSR generates HTML on the server; CSR renders content using client-side JavaScript.
- Hydration attaches client-side interactivity to server-rendered HTML.
- Reflow refers to layout recalculation; repaint updates visual appearance.

# **15. HTTP/1.1 vs HTTP/2 vs HTTP/3**

HTTP/1.1

HTTP/1.1

TLS

TCP

IP

HTTP/2

HTTP/2

TLS

TCP

IP

HTTP/3

HTTP/3

QUIC + TLS 1.3

UDP

IP

| Feature                   | HTTP/1.1                | HTTP/2 | HTTP/3                             |
| ------------------------- | ----------------------- | ------ | ---------------------------------- |
| Transport                 | TCP                     | TCP    | QUIC over UDP                      |
| Framing                   | Text-based              | Binary | Binary                             |
| Multiplexing              | No                      | Yes    | Yes                                |
| Header compression        | No built-in compression | HPACK  | QPACK                              |
| HTTPS security            | TLS                     | TLS    | Integrated TLS 1.3                 |
| TCP head-of-line blocking | Yes                     | Yes    | Avoided across independent streams |
| Connection migration      | No                      | No     | Supported                          |

## **15.1 HTTP multiplexing**

HTTP/1.1 — sequential requests on one connection

HTTP/2 — multiplexed streams on one connection

HTTP/2 interleaves frames belonging to different requests. HTTP/1.1 browsers often use multiple connections to achieve concurrency.

## **15.2 Why HTTP/3 uses QUIC**

TCP delivers a single ordered byte stream. If data is lost, later bytes cannot be delivered to the application until the missing bytes are recovered.

HTTP/2 multiplexes requests, but all streams still share the underlying TCP byte stream.

QUIC supports independent streams, allowing unaffected streams to continue when another stream experiences packet loss, subject to shared congestion and other protocol constraints.

```mermaid
flowchart TD
    A["Network packet lost"] --> B["HTTP/2 over TCP"]
    A --> C["HTTP/3 over QUIC"]
    B --> D["TCP ordered delivery blocked"]
    D --> E["Multiple HTTP streams may wait"]
    C --> F["Recover missing stream data"]
    F --> G["Other independent streams may continue"]
```

**Interview takeaway:** HTTPS does not always require TCP. HTTP/3 provides HTTPS using QUIC over UDP.

# **16. What happens when an IP address changes?**

## **16.1 When does an IP address change?**

| Scenario                                       | Possible IP change                        |
| ---------------------------------------------- | ----------------------------------------- |
| Laptop connects to another Wi-Fi network       | Private and public IP                     |
| Switching Wi-Fi to cellular                    | Client IP                                 |
| DHCP assigns a new address                     | Client private IP                         |
| ISP changes dynamic allocation                 | Public IP                                 |
| Cloud VM stops and starts                      | Ephemeral public IP                       |
| Cloud instance is replaced                     | Private or public IP                      |
| Kubernetes pod restarts or is replaced         | Pod IP                                    |
| Load balancer scales or changes infrastructure | Public endpoint IPs, depending on product |
| Application migrates to another provider       | Public endpoint IP                        |

A DHCP lease renewal does not necessarily change the assigned address.

## **16.2 What happens if the client IP changes?**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: TCP connection using IP A
    S-->>C: Response
    Note over C: Switch from Wi-Fi to cellular
    Note over C: IP changes from A to B
    C-xS: Existing TCP connection disrupted
    C->>S: Establish new TCP connection
    C->>S: TLS handshake or resumption
    C->>S: Resume application communication
```

Traditional TCP connections generally cannot migrate transparently to a new source IP because the connection is identified by its endpoint addresses and ports.

QUIC supports connection migration using connection IDs, subject to endpoint support and network path validation.

Application sessions can survive reconnects because cookies, session tokens and server-side state are usually independent of the underlying TCP connection.

## **16.3 What happens if the server IP changes?**

```mermaid
flowchart TD
    A["example.com points to IP A"] --> B["Server moves to IP B"]
    B --> C["Update authoritative DNS record"]
    C --> D["DNS caches may still contain IP A"]
    D --> E{"Cached TTL expired?"}
    E -->|No| F["Some clients still connect to IP A"]
    E -->|Yes| G["Resolve new IP B"]
    G --> H["Connect to new server"]
```

Example:

```mermaid
Before: example.com → 203.0.113.10
After:  example.com → 203.0.113.20
```

Updating the authoritative DNS record does not instantly update every resolver, browser and application cache. Existing connections also do not automatically migrate to the new address.

For planned migrations, reduce the DNS TTL sufficiently in advance, keep both endpoints operational during the transition where possible, and drain existing connections gracefully.

## **16.4 Does changing an IP invalidate the TLS certificate?**

Generally, no.

A standard website certificate authenticates the hostname, not the server's current IP address.

```mermaid
flowchart TD
    A["api.example.com"] --> B["Old IP"]
    A --> C["New IP"]
    B --> D["Valid certificate for api.example.com"]
    C --> E["Valid certificate for api.example.com"]
```

The new TLS endpoint must have an appropriate valid certificate and access to its corresponding private key. A certificate specifically issued for an IP address is a different case.

# **17. Who manages IP addresses in AWS and GCP?**

The fundamental principle of cloud application deployment is:

**Clients should depend on stable service endpoints, not individual server IP addresses.**

## **17.1 Production deployment architecture**

```mermaid
flowchart TD
    C["Client"] -.->|"DNS lookup"| DNS["Managed DNS"]
    DNS -.->|"Stable endpoint information"| C
    C --> LB["Public load balancer"]

    LB --> A["Instance A - private IP"]
    LB --> B["Instance B - private IP"]
    LB --> D["Instance C - private IP"]

    AS["Autoscaling / Orchestrator"] -.->|"Register or remove"| LB
    AS -.->|"Create or replace"| A
    AS -.->|"Create or replace"| B
    AS -.->|"Create or replace"| D
```

Application servers can be created, destroyed, replaced and scaled without requiring the public domain to change.

## **17.2 AWS example**

```mermaid
flowchart TD
    A["www.example.com"] --> B["Route 53 Alias record"]
    B --> C["Application Load Balancer DNS name"]
    C --> D["ALB node 1"]
    C --> E["ALB node 2"]
    D --> F["EC2 / ECS / EKS"]
    E --> F
```

| AWS service               | Responsibility                                         |
| ------------------------- | ------------------------------------------------------ |
| Route 53                  | Managed DNS                                            |
| Elastic IP                | Reserved public IPv4 address                           |
| Application Load Balancer | HTTP/HTTPS routing                                     |
| Network Load Balancer     | Transport-layer load balancing and static frontend IPs |
| Auto Scaling              | Creates and replaces instances                         |
| ACM                       | Certificate issuance and lifecycle management          |
| CloudFront                | CDN and public edge endpoint                           |

AWS manages the underlying addresses associated with an Application Load Balancer and updates its DNS records as the load balancer scales. You typically configure Route 53 to reference its managed endpoint rather than hardcoding its current IP addresses.

An AWS Network Load Balancer provides a static IP per enabled Availability Zone and can optionally use Elastic IP addresses.&#x20;

Elastic Load Balancing+1



An EC2 instance using an automatically assigned public IPv4 address generally receives a different address following a stop/start cycle. A normal reboot generally retains that address.&#x20;


Amazon Elastic Compute Cloud+1



## **17.3 Google Cloud example**

```mermaid
flowchart TD
    A["www.example.com"] --> B["Cloud DNS A record"]
    B --> C["Reserved static external IP"]
    C --> D["Google Cloud Load Balancer"]
    D --> E["Backend service"]
    E --> F["Compute Engine"]
    E --> G["GKE"]
    E --> H["Cloud Run via serverless NEG"]
```

| GCP service             | Responsibility                 |
| ----------------------- | ------------------------------ |
| Cloud DNS               | Managed DNS                    |
| Static external IP      | Reserved public address        |
| Cloud Load Balancing    | Managed traffic distribution   |
| Managed Instance Groups | Instance lifecycle and scaling |
| Certificate Manager     | Certificate management         |
| Cloud CDN               | Edge caching                   |

With GCP, you can reserve a static external IP for a supported load balancer and configure your domain's DNS record to point to it.

Backend IP addresses can change while the public frontend address remains stable. Reserving the frontend address also allows it to be retained across supported infrastructure changes.&#x20;

Google Cloud Documentation+1


## **17.4 Who is responsible for what?**

| Responsibility                                   | Owner                                             |
| ------------------------------------------------ | ------------------------------------------------- |
| Allocating infrastructure IPs                    | Cloud provider                                    |
| Updating AWS ALB-managed DNS addresses           | AWS                                               |
| Registering healthy backend instances            | Managed infrastructure or configured orchestrator |
| Configuring your custom domain                   | Developer / infrastructure team                   |
| Reserving static IPs when needed                 | Developer / infrastructure team                   |
| Updating DNS if an unmanaged endpoint changes    | Developer / automation                            |
| Certificate provisioning and renewal             | Managed certificate service, when configured      |
| Application deployment and scaling configuration | Developer / platform team                         |

Cloud providers automate many infrastructure changes, but they do not automatically manage every custom DNS record unless you configure the appropriate integration.

## **17.5 Kubernetes and changing IPs**

```mermaid
flowchart TD
    A["Application client"] --> B["Service DNS name"]
    B --> C["Kubernetes Service"]
    C --> D["Pod A"]
    C --> E["Pod B"]
    C --> F["Pod C"]
    G["Deployment controller"] -.->|"Replace unhealthy pod"| F
```

Pod IPs are ephemeral. Kubernetes Services provide stable logical endpoints and use mechanisms such as EndpointSlices to track changing backend endpoints.

For example:

```
products-service.default.svc.cluster.local
```

Applications communicate using service names rather than hardcoded pod IP addresses.

# **18. Network latency and performance**

RTT (Round-Trip Time) measures the time required for data to travel to a destination and for a response to return.

A traditional fresh HTTPS connection requires approximately:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: TCP SYN
    S-->>C: SYN-ACK
    Note over C,S: Approximately 1 RTT

    C->>S: ACK + TLS ClientHello
    S-->>C: TLS server handshake
    Note over C,S: Approximately 1 RTT

    C->>S: Finished + HTTP request
    S-->>C: HTTP response begins
    Note over C,S: Approximately 1 RTT + Server processing
```

### 
## **18.1 Performance optimization techniques**

| Technique              | Benefit                                          |
| ---------------------- | ------------------------------------------------ |
| DNS caching            | Avoid repeated DNS lookups                       |
| Connection pooling     | Reuse existing connections                       |
| HTTP keep-alive        | Avoid repeated connection establishment          |
| TLS session resumption | Reduce handshake overhead                        |
| CDN                    | Reduce geographic latency                        |
| HTTP/2                 | Multiplex requests                               |
| HTTP/3                 | Improve connection setup and stream independence |
| Preconnect             | Establish connections before they are needed     |
| DNS prefetch           | Resolve hostnames early                          |
| HTTP caching           | Avoid unnecessary downloads                      |
| Compression            | Reduce transferred data                          |
| Lazy loading           | Delay noncritical resource downloads             |

# **19. Practical exercises for software engineers**

These exercises can be performed using your Mac terminal, Chrome DevTools and Wireshark. Focus on understanding what each command reveals rather than memorizing the command alone.

## **Exercise 1 — Inspect DNS**

```
dig example.com

dig example.com A

dig example.com AAAA

dig example.com NS

dig example.com MX

dig example.com CAA
```

Inspect the DNS hierarchy:

```
dig +trace example.com
```

Query specific recursive resolvers:

```
dig @8.8.8.8 example.com

dig @1.1.1.1 example.com
```

Display only resolved records:

```
dig +short example.com
```

**Observe:** DNS records, TTL, query time, authoritative nameservers and differences between resolvers.

**Challenge:** Run the same query repeatedly and observe whether the TTL decreases.

## **Exercise 2 — Inspect your local network**

Find your network interfaces:

```
ifconfig
```

Find your default gateway:

```
route -n get default
```

Inspect your ARP cache:

```
arp -a
```

Inspect macOS DNS configuration:

```
scutil --dns
```

Check your public IP using an external service:

```
curl https://api.ipify.org
```

Compare your local private IP with your public IP.

**Challenge:** Connect to a mobile hotspot and repeat the commands. Determine which addresses changed.

## **Exercise 3 — Inspect network reachability and routing**

```
ping -c 4 example.com

traceroute example.com

nc -vz example.com 443
```

| Command    | What it reveals                             |
| ---------- | ------------------------------------------- |
| ping       | ICMP reachability and RTT                   |
| traceroute | Potential network hops toward destination   |
| nc         | Whether a TCP connection can be established |

A failed ping does not necessarily mean the website is unavailable. ICMP may be filtered while HTTPS works normally.

## **Exercise 4 — Inspect HTTP and HTTPS**

```
curl -v https://example.com
```

Inspect response headers:

```
curl -I https://example.com
```

Follow redirects:

```
curl -IL http://example.com
```

Compare protocol versions:

```
curl --http1.1 -v https://example.com

curl --http2 -v https://example.com
```

Check whether your installed curl supports HTTP/2 and HTTP/3:

```
curl -V
```

**Observe:** Destination IP, TCP connection, TLS negotiation, certificate validation, ALPN, request headers and response headers.

## **Exercise 5 — Inspect TLS certificates**

```
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -showcerts
```

Inspect important certificate fields:

```
openssl s_client \
  -connect example.com:443 \
  -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -text
```

Inspect expiration and issuer:

```
openssl s_client \
  -connect example.com:443 \
  -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -issuer -subject
```

**Observe:** Certificate chain, SAN, issuer, public key algorithm, validity period and signature algorithm.

**Challenge:** Understand why `-servername` matters when multiple HTTPS websites share one IP address.

## **Exercise 6 — Bypass DNS without breaking TLS**

This is particularly useful when debugging deployments, load balancers and DNS migrations.

```
IP=$(dig +short example.com A \
  | grep -E '^[0-9.]+$' \
  | head -1)

curl -v \
  --resolve "example.com:443:$IP" \
  https://example.com
```

`--resolve` overrides DNS resolution for the specified hostname and port while retaining the hostname for SNI, HTTP routing and certificate validation.

```mermaid
flowchart LR
    A["curl --resolve"] --> B["Override DNS answer"]
    B --> C["Connect to specified IP"]
    C --> D["Retain original hostname"]
    D --> E["Validate correct TLS certificate"]
```

Unlike simply accessing an IP address directly, this allows you to test a particular endpoint while preserving hostname-based HTTPS behavior.

## **Exercise 7 — Measure connection latency**

```
curl -o /dev/null -s \
  -w 'DNS: %{time_namelookup}s\nTCP: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n' \
  https://example.com
```

The reported times are cumulative.

| Phase                                  | Approximate calculation                |
| -------------------------------------- | -------------------------------------- |
| DNS                                    | `time_namelookup`                      |
| TCP                                    | `time_connect - time_namelookup`       |
| TLS                                    | `time_appconnect - time_connect`       |
| Request, network and server processing | `time_starttransfer - time_appconnect` |
| Download                               | `time_total - time_starttransfer`      |

## **Exercise 8 — Chrome DevTools**

Open DevTools using `Cmd + Option + I`, select the Network tab and reload a webpage.

[Measure And Optimize Time To First Byte (TTFB) | DebugBear](https://images.openai.com/static-rsc-4/L-TCyRHPzZ4qfL3QSkokDHPy4NIYrHUfrfVf59dLyZfnZj0As4XwCJ8glCF-I095lfcQBdvAjwJbrp-FdW3G19hb-PblkdM9XcZVbWx6UscVaojUp7yvPL9MvvSu9rdSts-btijo152mE_JII4rb1NJhGLRfmCPZitIQcdiPzGM?purpose=inline)

[debugbear.com](https://www.debugbear.com/docs/metrics/time-to-first-byte?utm_source=chatgpt.com)

Inspect an individual request's Timing, Headers and Response tabs.

| Timing field       | Meaning                         |
| ------------------ | ------------------------------- |
| Queueing           | Request waiting to start        |
| DNS Lookup         | Hostname resolution             |
| Initial connection | Transport connection            |
| SSL                | TLS negotiation                 |
| Request sent       | Request transmission            |
| Waiting (TTFB)     | Waiting for first response byte |
| Content download   | Receiving response data         |

**Challenge:** Compare the first navigation with subsequent requests. Look for reused connections, cached responses and missing DNS/TLS phases.

The Disable cache option primarily controls browser HTTP caching; it does not necessarily clear all DNS caches or close existing connections.

## **Exercise 9 — Inspect actual packets using Wireshark**

[Boomi User Community](https://images.openai.com/static-rsc-4/HB29tove8l5Tw-1d7SPergT7KnaHkjP1pA0VaEqjm6MHL1OM-idJdoP1g0BuvtT0xsroLzvaHsxadK48EgN6_ZTgLutmHeKqJgAR3D_2F32mrZh8kAfvzJXfCq-BwOZvDqVIo1fPhfXAFOo_aimcN5prABxVGRavSIij8NBybrM?purpose=inline)

[community.boomi.com](https://community.boomi.com/s/article/FTPS-connector-fails-with-com-boomi-connector-ConnectorException-Error-setting-up-FTP-connection-java-net-SocketTimeoutException-Read-timed-out?utm_source=chatgpt.com)

Capture authorized traffic on your active network interface.

Useful Wireshark display filters:

```
dns

tcp

udp

tls

quic

tcp.flags.syn == 1

tcp.analysis.retransmission

tcp.port == 443

tls.handshake.type == 1
```

Observe DNS queries, SYN/SYN-ACK/ACK, TLS ClientHello, ServerHello and encrypted application data.

With TLS 1.3, the server certificate itself is normally encrypted during the handshake. Wireshark cannot generally decrypt HTTPS traffic without access to suitable session secrets.

## **Exercise 10 — Build a local client-server application**

Start a simple HTTP server:

```
python3 -m http.server 8080 --bind 127.0.0.1
```

From a different terminal:

```
curl -v http://localhost:8080
```

Inspect the listening port:

```
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Inspect active network connections:

```
netstat -an -p tcp
```

Try another port where nothing is listening:

```
curl -v http://localhost:9090
```

Understand the difference between a successful connection, connection refused and connection timeout.

# **20. Debugging networking problems**

A senior software engineer should be able to identify which layer is failing instead of treating every networking issue as an application problem.

```mermaid
flowchart TD
    A["Website or API unavailable"] --> B{"DNS resolves?"}
    B -->|No| C["Check DNS records and resolver"]
    B -->|Yes| D{"TCP connection succeeds?"}
    D -->|No| E["Check port, routing, firewall, listener"]
    D -->|Yes| F{"TLS handshake succeeds?"}
    F -->|No| G["Check certificates, SNI, chain, TLS settings"]
    F -->|Yes| H{"HTTP response successful?"}
    H -->|No| I["Check load balancer, backend and status code"]
    H -->|Yes| J{"Browser application works?"}
    J -->|No| K["Check CORS, JavaScript, rendering and auth"]
    J -->|Yes| L["Request successful"]
```

| Error                         | Likely area to investigate                               |
| ----------------------------- | -------------------------------------------------------- |
| NXDOMAIN                      | Domain or DNS record                                     |
| DNS timeout                   | Recursive resolver or network                            |
| Connection refused            | Port listener or actively rejecting firewall             |
| Connection timed out          | Routing, firewall, packet loss or unreachable server     |
| Certificate expired           | Certificate lifecycle                                    |
| Certificate hostname mismatch | SAN, hostname or SNI configuration                       |
| Certificate authority invalid | Trust store or certificate chain                         |
| HTTP 401                      | Authentication                                           |
| HTTP 403                      | Authorization or access policy                           |
| HTTP 502                      | Invalid upstream response or upstream connection failure |
| HTTP 503                      | Service unavailable or no healthy backend                |
| HTTP 504                      | Upstream timeout                                         |
| CORS error                    | Browser cross-origin policy                              |
| High TTFB                     | Network, backend processing or upstream dependencies     |
| Slow page rendering           | Resources, JavaScript, CSS or browser performance        |

Useful debugging order:

```
dig → nc → openssl → curl → DevTools → Application logs
```

# **21. Important software engineering interview questions**

### **Interview flashcards**


Try answering each question before revealing the answer.

1. What happens when you type a URL into a browser?

The browser parses the URL, checks caches, resolves DNS, establishes a transport connection, negotiates TLS for HTTPS, validates the server identity, sends an HTTP request, receives and decrypts the response, and processes resources for rendering.



2. What is the difference between DNS and IP?

DNS resolves names to records such as IP addresses. IP provides addressing and routing between networks.



3. Why do we need TCP if we already have IP?

IP provides best-effort packet delivery. TCP adds reliable, ordered byte-stream delivery, retransmission, flow control and congestion control.



4. Why does TCP need a three-way handshake?

It synchronizes initial sequence numbers and confirms bidirectional communication between both endpoints.



5. What happens when a TCP packet is lost?

TCP detects missing data through acknowledgment information or timers, retransmits it and delivers bytes to the application in order.



6. What is the difference between TCP and TLS?

TCP provides reliable transport. TLS provides authentication, confidentiality and integrity.



7. How do the client and server exchange encryption keys?

Modern TLS commonly uses ephemeral Diffie–Hellman key agreement. Both sides exchange public key shares and independently derive shared secrets and traffic keys.



8. Is the TLS certificate used to encrypt every request?

No. In TLS 1.3, the certificate and private-key signature authenticate the server. Symmetric traffic keys protect application data.



9. Why can't an attacker calculate the same shared secret?

Secure Diffie–Hellman parameters make deriving the shared secret from public key shares computationally infeasible. Signatures authenticate the exchange.



10. How does the browser trust a Certificate Authority?

The browser or operating system maintains trusted root certificates. It validates the certificate chain, hostname, validity, signatures and applicable security policies.



11. Does a CA participate in every TLS handshake?

No. The CA signs certificates during issuance. Browsers normally validate the chain locally, although additional certificate-related checks may require network requests.



12. Can multiple HTTPS websites share one IP address?

Yes. SNI identifies the desired hostname during TLS negotiation. The HTTP Host header or authority identifies the destination application.



13. What happens if a certificate expires?

New TLS handshakes normally fail certificate validation. Existing established TLS sessions may continue until closed.



14. What happens if the server IP changes?

DNS must resolve to the new endpoint unless a stable managed frontend already abstracts the change. Cached records and existing connections may temporarily reference the old address.



15. Why does HTTPS not always use TCP?

HTTP/3 uses QUIC over UDP with integrated TLS 1.3 security.



16. What is a reverse proxy?

An intermediary that receives client requests and forwards them to backend servers. It can perform TLS termination, caching, routing and security filtering.



17. What is the difference between an L4 and L7 load balancer?

L4 balances traffic using transport-level information. L7 understands application protocols such as HTTP and can route by hostname, path or headers.



18. Does HTTPS prevent XSS and CSRF?

No. HTTPS secures data in transit. XSS and CSRF are application-layer security problems.



19. What is the difference between a cookie and a session?

A cookie is data stored by the client and sent with applicable requests. A session represents application state associated with a user or client, often maintained on a server.



20. Is HTTP stateless even when TCP connections are persistent?

Yes. HTTP requests do not inherently depend on previous requests. Connection persistence and application session state are separate concepts.



21. Why might curl work but a browser request fail?

Browser-specific policies such as CORS, mixed-content restrictions, cookie policies, CSP or browser-specific certificate settings may cause failures.



22. What happens if an HTTP request times out after the server processes it?

The client may not know whether the operation succeeded. Retrying non-idempotent operations can cause duplicates; idempotency keys and server-side deduplication help.



23. What is the difference between a firewall and a WAF?

A network firewall commonly filters using network and transport information. A WAF inspects HTTP application traffic and applies application-level rules.



24. Why is a CDN faster?

It can serve cached responses from geographically closer locations, reduce origin requests and optimize network connection handling.



25. What happens when a Kubernetes pod IP changes?

The Service remains the logical endpoint while Kubernetes updates the set of backend endpoints. Clients should avoid depending on individual pod IPs.



26. What is the difference between DNS TTL and IP TTL?

DNS TTL controls how long a record can be cached. IPv4 packet TTL limits how many routing hops a packet can traverse.

# **22. Interview-ready answer: What happens when you type google.com into a browser?**

This is a good 90-second answer to practice aloud.

> First, the browser parses the URL and checks its caches. If necessary, it performs DNS resolution to obtain an IP address for the hostname.
>
> The operating system routes packets toward that IP address using the local network, default gateway and internet routing infrastructure.
>
> For traditional HTTPS, the browser establishes a TCP connection using the three-way handshake. It then performs a TLS handshake, where the client and server negotiate cryptographic parameters, derive shared traffic keys and authenticate the server using its certificate and the trusted Certificate Authority chain.
>
> Once the secure connection is established, the browser encrypts and sends an HTTP request. The request may reach a CDN, reverse proxy or load balancer, which can serve cached content or forward the request to an application server.
>
> The application processes the request, potentially communicating with databases or other services, and returns an HTTP response.
>
> The browser receives the data, reassembles it, decrypts it and verifies its integrity. It then parses HTML, CSS and JavaScript, requests additional resources, and renders the webpage.
>
> Modern browsers optimize this process through DNS caching, connection reuse, TLS session resumption, HTTP/2 multiplexing, CDNs and HTTP/3 over QUIC.

# **23. Final cheat sheet**

**DNS — Where is the server?**

Resolve hostname to endpoint information.

**IP — How do I reach it?**

Address and route packets.

**TCP — How do I deliver data reliably?**

Ordering, acknowledgments and retransmission.

**Certificate — Who is the server?**

Associate identity with public key.

**CA — Why should I trust it?**

Establish a verifiable certificate chain.

**ECDHE — How do we establish a secret?**

Derive shared secrets independently.

**TLS — How do we communicate securely?**

Authenticate, encrypt and verify integrity.

**HTTP — What are we exchanging?**

Define application requests and responses.

**Load balancer — Which instance handles it?**

Route traffic to healthy backends.

**Browser — How do I display it?**

Process resources and render content.

```mermaid
flowchart TD
    A["DNS: Discovery"] --> B["IP: Routing"]
    B --> C["TCP or QUIC: Transport"]
    C --> D["TLS: Secure communication"]
    E["CA and certificates: Trust"] --> D
    F["Cryptographic key agreement"] --> D
    D --> G["HTTP: Request and response"]
    G --> H["Application and infrastructure"]
    H --> I["Browser: Rendering"]
```

The most important mental model is **separation of responsibilities**. DNS, IP, TCP, TLS and HTTP solve different problems and work together through abstraction and layering.
