# Chapter 27 — QUIC and HTTP/3

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Explain the handshake delay, HOL blocking, and ossification that the stack of TCP, TLS, and HTTP/2 suffers from
> 2. Explain how QUIC identifies a connection by connection ID and how connection migration proceeds
> 3. Compute the time to the first response for the 1-RTT and 0-RTT handshakes and explain the replay attack risk of 0-RTT
> 4. Explain how streams, packet numbers, and loss detection in QUIC differ from TCP
> 5. Explain how HTTP/3 maps HTTP messages onto QUIC streams and the role of QPACK

---

## Table of Contents

- [1. Limits of the TCP, TLS, and HTTP/2 Stack](#1-limits-of-the-tcp-tls-and-http2-stack)
  - [1.1 Round Trips of the Handshakes](#11-round-trips-of-the-handshakes)
  - [1.2 HOL Blocking at the TCP Layer](#12-hol-blocking-at-the-tcp-layer)
  - [1.3 Ossification by Middleboxes](#13-ossification-by-middleboxes)
- [2. Structure of QUIC](#2-structure-of-quic)
  - [2.1 A Transport Protocol over UDP](#21-a-transport-protocol-over-udp)
  - [2.2 Connection IDs and Connection Migration](#22-connection-ids-and-connection-migration)
- [3. Connection Establishment](#3-connection-establishment)
  - [3.1 The 1-RTT Handshake](#31-the-1-rtt-handshake)
  - [3.2 0-RTT and Replay Attacks](#32-0-rtt-and-replay-attacks)
- [4. Streams and Reliable Delivery](#4-streams-and-reliable-delivery)
  - [4.1 Streams](#41-streams)
  - [4.2 Packet Numbers and Acknowledgments](#42-packet-numbers-and-acknowledgments)
  - [4.3 Loss Detection and Congestion Control](#43-loss-detection-and-congestion-control)
- [5. HTTP/3](#5-http3)
  - [5.1 Mapping HTTP Messages onto QUIC Streams](#51-mapping-http-messages-onto-quic-streams)
  - [5.2 Standardization and Deployment](#52-standardization-and-deployment)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Limits of the TCP, TLS, and HTTP/2 Stack

HTTP/2 in Chapter 3 interleaves several requests and responses on one TCP connection, and TLS in Chapter 26 adds confidentiality, integrity, and server authentication to that TCP connection. Secure web communication (HTTPS) runs on this stack of HTTP/2, TLS, and TCP. Because the three layers were designed separately, the stack has three limits [1].

### 1.1 Round Trips of the Handshakes

Before a client can send its first HTTP request, it must complete two handshakes one after the other. The TCP three-way handshake (Section 5.1 of Chapter 8) takes one round trip, and the TLS handshake on top of it (Section 6.3 of Chapter 26) takes two. In Figure 9 of Chapter 26, the client can send (3) and (5) only after receiving (2), and can send application data only after receiving (6).

**Example.** With an RTT of 100 ms, and ignoring server processing time and message transmission time, find the time at which the first HTTP response starts to arrive on a new connection. As in Section 5.4 of Chapter 3, the third segment of the TCP handshake is sent together with the next message.

| Time | Client receives | Client sends |
|:-----|:-----|:-----|
| 0 ms | Nothing | TCP SYN |
| 100 ms | TCP SYN + ACK | TCP ACK and TLS (1) list of algorithms, client nonce |
| 200 ms | TLS (2) chosen algorithms, certificate, server nonce | TLS (3) encrypted PMS and (5) MAC of the handshake messages |
| 300 ms | TLS (6) MAC of the handshake messages | HTTP request |
| 400 ms | Start of the HTTP response | Nothing |

*Table 1. Timeline until the first HTTP response over TCP and TLS (RTT = 100 ms)*

The first response takes 4 RTT = 400 ms, and 3 RTT of that is spent before the request is even sent. This is twice the 2 RTT computed without TLS in Section 5.4 of Chapter 3.

TLS 1.3, standardized in 2018, reduced the TLS handshake to one round trip [2]. In the handshake of Chapter 26, the client could send the encrypted PMS only after receiving the server's certificate. In TLS 1.3, the client puts its public value for Diffie-Hellman key agreement (Section 2.9 of Chapter 26) in its first message, so the server can compute the session keys after receiving only that message. The server returns its own public value, its certificate, and the MAC of the handshake messages all at once, and the client sends the HTTP request together with its own MAC as soon as it receives them. The TCP handshake still remains separate, so the first response takes 3 RTT = 300 ms.

### 1.2 HOL Blocking at the TCP Layer

> **Definition:** **Head-of-the-line (HOL) blocking** is the phenomenon in which earlier data cannot be processed, so later data that is ready must wait along with it.

Chapter 13 showed this phenomenon when the packet at the front of a router input queue blocks the packets behind it. At the transport layer, the ordering guarantee of TCP produces the same phenomenon. TCP treats the whole connection as one byte stream and passes received bytes to the application only in sequence number order (Chapter 8). When a segment in the middle is lost, later segments that have arrived wait in the receive buffer until the retransmitted segment fills the gap.

Because HTTP/2 interleaves several responses on one TCP connection, this waiting spreads to unrelated responses. Suppose a server sends three responses A, B, and C on one connection, carrying A in segments 1 and 4, B in segments 2 and 5, and C in segments 3 and 6, and segment 2 is lost.

```text
sent:       [1:A] [2:B] [3:C] [4:A] [5:B] [6:C]
arrived:    [1:A]  lost [3:C] [4:A] [5:B] [6:C]
delivered:  [1:A]  3, 4, 5, 6 wait in the receive buffer for segment 2
```

*Figure 1. Loss of one segment stalling all three responses on a TCP connection*

Even though segments 3-6 arrive, TCP does not pass them to HTTP/2 until segment 2 arrives again. Only data of B was lost, yet the rest of A and all of C stall with it. The reason is that TCP does not know which response the bytes it carries belong to [3].

### 1.3 Ossification by Middleboxes

It may seem that both problems could be solved by changing TCP, but TCP has become a protocol that is hard to change and deploy. Internet paths contain middleboxes such as NAT routers and firewalls (Chapters 12 and 24), which inspect and rewrite the unencrypted TCP header. Firewalls block packets of an unfamiliar form and NATs can rewrite only the transport headers they know, so a segment carrying a new TCP extension, or a packet of a new transport protocol that is neither TCP nor UDP, may be dropped somewhere on the path [1].

> **Definition:** **Ossification** is the phenomenon in which middleboxes on the path come to depend on a particular form of a protocol, so that extending or changing the protocol becomes hard to deploy.

For example, TCP Fast Open, which tried to remove the round trip of connection setup by carrying data in the first segment of a connection, could not be deployed widely because a small number of paths did not pass the extension [4]. In addition, TCP is implemented in the operating system kernel, so using a changed TCP requires the operating systems of the end systems to be updated [1].

A new transport protocol therefore needs two properties to be deployable. It must be carried in UDP datagrams, which middleboxes already pass, and it must encrypt its control information so that middleboxes cannot depend on it. QUIC in Section 2 starts from these two properties.

---

<br>

## 2. Structure of QUIC

### 2.1 A Transport Protocol over UDP

> **Definition:** **QUIC** is a transport protocol that runs over UDP and provides connection establishment, encryption, stream multiplexing, reliable delivery, flow control, and congestion control in one protocol.

QUIC grew out of a protocol that Google began experimenting with in 2013 [1] and was standardized as RFC 9000 of the IETF in May 2021 [5]. QUIC is a name, not an acronym. UDP provides only demultiplexing by port number and a checksum (Chapter 6), so QUIC itself does everything else that TCP did, inside the payload of UDP datagrams. QUIC can be implemented in user space instead of the kernel, so the transport protocol can be changed just by updating the application [1].

```text
+-----------+        +---------------------+
|  HTTP/2   |        |       HTTP/3        |
+-----------+        +---------------------+
|    TLS    |        |        QUIC         |
+-----------+        | (TLS 1.3 handshake) |
|    TCP    |        +---------------------+
+-----------+        |         UDP         |
|    IP     |        +---------------------+
+-----------+        |         IP          |
                     +---------------------+
```

*Figure 2. The protocol stack of HTTP/2 and the protocol stack of HTTP/3*

> **Definition:** A **frame** is a unit that makes up the payload of a QUIC packet and, depending on its type, carries one kind of information such as application data, acknowledgments, or handshake messages.

The unit that QUIC exchanges is the packet, and a packet consists of a header and one or more frames. A STREAM frame carries application data, an ACK frame carries acknowledgments, and a CRYPTO frame carries handshake messages [5]. What TCP did with fixed header fields QUIC does with frames, so one packet can carry data of several streams together with acknowledgments.

```text
UDP datagram
+------------+--------------------+-------------------------------+
| UDP header | QUIC packet header | QUIC packet payload           |
|            | connection ID,     | frame | frame | ...           |
|            | packet number      | (STREAM, ACK, CRYPTO, ...)    |
+------------+--------------------+-------------------------------+
```

*Figure 3. Structure of a QUIC packet carried in a UDP datagram*

In packets sent after the connection is established, all frames are encrypted and authenticated, and the packet number in the header is hidden as well [6]. Middleboxes cannot read or rewrite the information that corresponds to the sequence number, acknowledgment number, and window size of TCP, so the ossification of Section 1.3 is unlikely to occur.

### 2.2 Connection IDs and Connection Migration

A TCP connection is identified by the 4-tuple of source IP address, source port number, destination IP address, and destination port number (Section 3.3 of Chapter 6). If any one of the four values changes, the connection breaks. When a mobile phone moves from Wi-Fi to a cellular network and its IP address changes, or when a NAT router (Section 9.4 of Chapter 12) deletes a translation table entry and recreates it with a different port number, the server no longer recognizes the segments that arrive afterward as belonging to the existing connection. The client must repeat the TCP handshake and the TLS handshake from the beginning.

> **Definition:** A **connection ID** is an identifier carried in the header of a QUIC packet that indicates the connection the packet belongs to; it is chosen by the endpoint that will receive the packet and announced to the peer.

A QUIC endpoint finds the connection by the connection ID, not by the address and port number of the arriving packet [5]. Therefore, even if the address of the client changes, the state of the connection, such as the keys, the streams, and the flow control limits, is preserved.

> **Definition:** **Connection migration** is the move of an endpoint to a different address while the QUIC connection is kept.

When a client that was communicating with a server from 192.0.2.10:50000 on Wi-Fi moves to 198.51.100.7:41000 on a cellular network, connection migration proceeds in the following order [5].

1. The client sends packets from the new address. As the destination connection ID, it uses one that has not been used yet among the several connection IDs the server announced in advance. If the same connection ID were used on both paths, an observer of the paths could link the traffic of the two addresses to the same connection.
2. The server finds the connection by the connection ID and notices that the source address has changed. The server sends its subsequent packets to the new address at once and starts **path validation**. It sends a PATH_CHALLENGE frame containing an unpredictable value to the new address, and when a PATH_RESPONSE frame containing the same value returns, it concludes that the peer does receive packets at that address. Because the packet might come from an attacker who spoofed the address, until validation completes the server sends to that address at most three times the amount of data it has received from it.
3. When validation completes, the server sends data to the new address without this limit. Because the capacity and RTT of the new path may differ from those of the old path, the server resets its congestion control state and RTT estimate to their initial values. It need not reset them when only the port number has changed.

> **Caution:** Connection migration in RFC 9000 covers a change of the client's address, and it can start only after the handshake is finished [5].

---

<br>

## 3. Connection Establishment

### 3.1 The 1-RTT Handshake

QUIC merges transport-layer connection establishment and the TLS 1.3 handshake into one. The TLS handshake messages are carried in CRYPTO frames of QUIC packets instead of a TCP byte stream, and QUIC parameters such as connection IDs and the initial flow control limits are carried inside the TLS messages and authenticated with them [5], [6]. The TLS records of Section 6.2 of Chapter 26 are not used; QUIC encrypts packets directly with the keys obtained from the handshake [6].

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Initial packet, CRYPTO (ClientHello, client's Diffie-Hellman public value)
    S->>C: Initial packet, CRYPTO (ServerHello, server's Diffie-Hellman public value)
    S->>C: Handshake packet, CRYPTO (certificate, Finished)
    Note over C: Computes the session keys and authenticates the server (after 1 RTT)
    C->>S: Handshake packet, CRYPTO (Finished)
    C->>S: 1-RTT packet, STREAM (HTTP request)
    S->>C: 1-RTT packet, STREAM (HTTP response)
```

*Figure 4. The 1-RTT handshake of QUIC*

In Figure 4, Initial, Handshake, and 1-RTT are packet types, and Finished is the MAC of the handshake messages that corresponds to (5) and (6) in Section 6.3 of Chapter 26. The client can send application data as soon as it receives the server's reply, 1 RTT after sending its first packet. This is why the handshake is called the 1-RTT handshake. Continuing the example of Section 1.1, the client sends its first packet at 0 ms and receives the server's reply at 100 ms, when it sends the HTTP request, so the first HTTP response starts to arrive at 2 RTT = 200 ms.

### 3.2 0-RTT and Replay Attacks

> **Definition:** **0-RTT** is a way of establishing a connection in which application data is encrypted with a secret value received on an earlier connection and sent together with the first packet of the handshake.

When a client connects to the same server again, one more round trip can be removed. During a connection, the server gives the client a secret value to use on the next connection. On the next connection, the client sends, together with its first packet, application data encrypted with a key derived from this value in a 0-RTT packet [2], [6]. Because the request is sent without waiting for the server's reply, the first HTTP response in the example of Section 1.1 starts to arrive at 1 RTT = 100 ms.

| Stack | Round trips before the request | Until the first response | With RTT = 100 ms |
|:-----|:-----|:-----|:-----|
| TCP, TLS (Section 6.3 of Chapter 26), HTTP | 3 | 4 RTT | 400 ms |
| TCP, TLS 1.3, HTTP | 2 | 3 RTT | 300 ms |
| QUIC 1-RTT handshake, HTTP/3 | 1 | 2 RTT | 200 ms |
| QUIC 0-RTT, HTTP/3 | 0 | 1 RTT | 100 ms |

*Table 2. Time until the first HTTP response starts to arrive on a new connection*

0-RTT data is protected more weakly than the rest of the data. In Section 6.3 of Chapter 26, what prevented the connection replay attack was the nonce that the server sends fresh for each connection. The key for 0-RTT data, however, is made before the server's reply is received, so it does not depend on the server nonce of that connection [2]. If an attacker copies the client's first packets and sends them to the server again, the server may accept the same 0-RTT data once more as a valid request.

> **Caution:** A request sent in 0-RTT may be processed more than once at the server [7]. 0-RTT should carry only requests whose result is the same when processed several times, such as a GET request that reads a page, and requests that change the state of the server, such as an order or a money transfer, must be sent after the handshake is finished. The responsibility for managing this risk lies with the application protocol, not with QUIC [6].

---

<br>

## 4. Streams and Reliable Delivery

### 4.1 Streams

> **Definition:** A **stream** is an independent byte stream with guaranteed order inside a QUIC connection; one connection carries several streams at the same time.

A TCP connection is one byte stream, whereas a QUIC connection holds several streams. Each stream has a number called the stream ID, and a STREAM frame carries the stream ID, the offset, which is the byte position of the data within that stream, and the data [5]. The receiver passes data to the application in offset order separately for each stream. Order is guaranteed only within one stream, and order between different streams is not guaranteed.

This structure removes the HOL blocking of Section 1.2. In the same example, suppose responses A, B, and C are each carried on their own stream, packets 1 and 4 carry data of stream A, packets 2 and 5 carry B, packets 3 and 6 carry C, and packet 2 is lost.

```text
sent:       [1:A] [2:B] [3:C] [4:A] [5:B] [6:C]
arrived:    [1:A]  lost [3:C] [4:A] [5:B] [6:C]
stream A:   data of packets 1 and 4 delivered
stream B:   data of packet 5 waits for the data of packet 2
stream C:   data of packets 3 and 6 delivered
```

*Figure 5. Loss of one packet stalling only one stream of a QUIC connection*

When packets 3-6 arrive, QUIC passes the data of streams A and C to the application immediately. Only stream B waits until the data that was carried in packet 2 arrives again.

> **Caution:** HOL blocking disappears only between streams. Within one stream, later data waits until earlier data arrives, just as in TCP. Moreover, if one packet carries data of several streams, the loss of that packet stalls all of those streams [5].

Flow control (Section 8 of Chapter 8) operates at two levels. The receiver announces a limit on the bytes it can receive for each stream, and separately a limit for the connection as a whole. The stream limit prevents one stream from taking over the receive buffer, and the connection limit bounds the total memory the receiver commits to the connection [5].

### 4.2 Packet Numbers and Acknowledgments

The TCP sequence number does two jobs at once. It indicates where a byte lies in the stream, and it also indicates which segment has been acknowledged. A retransmitted segment has the same sequence number as the original, so when an acknowledgment arrives, the sender cannot tell whether it is for the original segment or for the retransmission. Because of this ambiguity, Karn's algorithm in Section 10.5 of Chapter 8 discarded the RTT samples of retransmitted segments.

QUIC separates the two roles. The position of data is given by the stream ID and offset of the STREAM frame, and the order of transmission is given by the packet number [8].

> **Definition:** A **packet number** is a number that a QUIC sender assigns in increasing order each time it sends a packet; the same number is never used twice for packets of the same kind in one connection.

A lost packet is not sent again as it was. The information carried by the frames of the lost packet is put into new frames and sent in a packet with a new packet number [5]. For example, if packet 2, which carried offsets 0-999 of stream B, is lost, the data of the same offsets 0-999 travels in packet 7. An acknowledgment for packet 7 cannot be for packet 2, so there is no ambiguity, and an RTT sample can be taken even from data sent again [8].

An ACK frame carries several ranges of received packet numbers. Unlike the TCP SACK option, which holds at most four blocks because of the limited option space (Section 11.6 of Chapter 8), it can hold many ranges, so the sender knows exactly which packets were received and which were not even on a path with many losses. An ACK frame also reports the time by which the receiver deliberately delayed the acknowledgment, so the sender subtracts this time when estimating the RTT [8].

### 4.3 Loss Detection and Congestion Control

Loss detection in RFC 9002 rewrites the methods of TCP on top of packet numbers [8]. An unacknowledged packet is declared lost when a packet sent after it has been acknowledged and one of the following two conditions holds.

- **Packet threshold.** Its number is smaller than the largest acknowledged packet number by 3 or more. This corresponds to fast retransmit (Section 9.8 of Chapter 8), which declares a loss on three duplicate ACKs.
- **Time threshold.** It was sent longer ago than 9/8 of the RTT. This margin is kept so that packets arriving slightly out of order are not mistaken for losses.

**Example.** A sender sent packets 1-6 in a row and only packet 2 was lost. When packet 3 is acknowledged, the largest acknowledged number is 3 and 3 - 2 = 1, so packet 2 is not yet lost. When packet 4 is acknowledged, 4 - 2 = 2. When packet 5 is acknowledged, 5 - 2 = 3 reaches the packet threshold, so the sender declares packet 2 lost and sends its data in packet 7.

If the last packet sent is lost, no later packet will be acknowledged, so the two rules do not work. For this case the sender keeps a **probe timeout (PTO)** timer. When the timer expires, the sender sends one or two more packets to elicit an acknowledgment. The expiry of the timer is not itself treated as a loss; when a new acknowledgment arrives, loss is declared by the two rules above [8]. The PTO value is computed from the RTT estimate and its deviation, much like the TCP retransmission timeout (Section 10.3 of Chapter 8).

The response after a loss is declared is the same as in Chapter 9. Congestion control in RFC 9002 follows the TCP Reno family: it uses slow start and congestion avoidance and halves the congestion window when a loss is detected. A sender may choose a different congestion control algorithm [8]. Congestion control operates per connection, not per stream [3]. However many streams there are, there is one congestion window, so unlike the parallel TCP connections of Section 9.3 of Chapter 9, increasing the number of streams does not take a larger share of the bottleneck link.

---

<br>

## 5. HTTP/3

### 5.1 Mapping HTTP Messages onto QUIC Streams

> **Definition:** **HTTP/3** is the version of HTTP that carries HTTP requests and responses on QUIC streams.

HTTP/3 was standardized as RFC 9114 in June 2022. The meaning of HTTP messages, such as methods, status codes, and headers (Sections 5.5-5.6 of Chapter 3), is unchanged, and only the way messages are placed on the transport layer differs [3]. The client opens a new bidirectional stream for each request and sends the request on it, and the server sends the response on the same stream. One stream carries exactly one pair of request and response. The multiplexing that HTTP/2 performed by itself on top of TCP is replaced by QUIC streams, so, as seen in Section 4.1, the loss of one response does not stall other responses.

HTTP/3 compresses the headers of requests and responses with **QPACK**. Header compression has both sides remember previously sent headers in a table and send only the table index when the same header appears again; QPACK is designed so that this table stays consistent even when the data of the streams arrives in an order different from the order sent, which keeps header compression from bringing back HOL blocking between streams [9].

A client does not know in advance whether a server supports HTTP/3, so when the server puts a header such as `Alt-Svc: h3=":443"` in an HTTP response over TCP to announce that the same service is also offered over HTTP/3 on UDP port 443, the client can attempt a QUIC connection afterward [3]. On a network that blocks UDP the QUIC connection fails, so the client falls back to TLS over TCP [7].

| Item | HTTP/2, TLS, TCP | HTTP/3, QUIC, UDP |
|:-----|:-----|:-----|
| Round trips before the request on a new connection | 2 with TLS 1.3 | 1, or 0 when connecting again |
| Unit of multiplexing | HTTP/2 streams on one byte stream | QUIC streams |
| When one packet is lost | All responses on the connection stall | Only the streams with data in that packet stall |
| Identification of a connection | 4-tuple of addresses and port numbers | Connection ID |
| Identification of a retransmission | Same sequence number as the original | New packet number |
| Scope of encryption | TCP payload (the TCP header is plaintext) | All frames and the packet number |

*Table 3. Comparison of the protocol stack of HTTP/2 and the protocol stack of HTTP/3*

### 5.2 Standardization and Deployment

In 2017, before standardization, Google estimated that the QUIC it had deployed carried about 7% of all Internet traffic [1]. In the survey by W3Techs, 41.9% of all websites used HTTP/3 in December 2026 [10]. The latter value is a share of websites, not of traffic. Meanwhile, measurements in 2016 found that 3-5% of networks blocked all UDP traffic [7], so clients and servers that use HTTP/3 also support HTTP over TCP.

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Handshake delay | Because the TCP handshake and the TLS handshake are separate, 3 RTT with the TLS of Chapter 26 and 2 RTT with TLS 1.3 pass before the request is sent. |
| HOL blocking at the TCP layer | TCP delivers the whole connection as one byte stream, so the loss of one segment stalls all responses of HTTP/2. |
| Ossification | Middleboxes depend on the form of the plaintext TCP header, which makes TCP extensions and new transport protocols hard to deploy. |
| QUIC | It provides connection establishment, encryption, streams, reliable delivery, flow control, and congestion control together over UDP and was standardized as RFC 9000 (2021). |
| Packets and frames | A packet consists of a header and frames, and all frames and the packet number are encrypted so that middleboxes cannot read or rewrite them. |
| Connection ID | The connection is found by an identifier chosen by the receiving endpoint, so it survives a change of the client's address or port number. |
| Connection migration | When the client sends packets from a new address with a new connection ID, the server performs path validation and resets its congestion control state to the initial values. |
| 1-RTT handshake | Transport-layer connection establishment and the TLS 1.3 handshake are merged, and the request is sent after 1 RTT. |
| 0-RTT | The request is sent with the first packet using a secret value from an earlier connection, but it is exposed to replay attacks and is used only for requests that may be repeated. |
| Stream | Order is guaranteed only within a stream, so the loss of a packet stalls only the streams with data in that packet. |
| Packet number | It increases with every packet and is never reused, and data sent again travels in a packet with a new number, so acknowledgments are unambiguous. |
| Loss detection | An unacknowledged packet that is smaller than the largest acknowledged number by 3 or more, or older than 9/8 of the RTT, is declared lost, and tail losses are probed with the PTO. |
| Congestion control of QUIC | It uses slow start, congestion avoidance, and halving of the TCP Reno family per connection, and it can be replaced with another algorithm. |
| HTTP/3 | It carries one pair of request and response on one QUIC stream, compresses headers with QPACK, and was standardized as RFC 9114 (2022). |

---

<br>

## Self-Check Questions

1. **Time to the first response:** The RTT is 60 ms, and processing time and transmission time are ignored. Find the time at which the first HTTP response starts to arrive on a new connection for (a) TCP and the TLS of Section 6.3 of Chapter 26, (b) TCP and TLS 1.3, (c) the 1-RTT handshake of QUIC, and (d) 0-RTT of QUIC. Also, for a second request sent on the same connection after it is established, how long after the request is sent does the response start to arrive in each case?

   <details>
   <summary>Answer</summary>

   (a) The TCP handshake takes 1 RTT, the TLS handshake 2 RTT, and the request and response 1 RTT, so 4 × 60 = 240 ms. (b) The TLS handshake shrinks to 1 RTT, so 3 × 60 = 180 ms. (c) The handshake takes 1 RTT and the request and response 1 RTT, so 2 × 60 = 120 ms. (d) The request is sent with the first packet, so 1 × 60 = 60 ms. The second request needs no handshake, so in all four cases the response starts to arrive 1 RTT = 60 ms later. The difference appears only when a connection is newly established.

   </details>

2. **Scope of HOL blocking:** A server sends two responses X and Y on one connection. Of five segments (packets in QUIC), 1, 3, and 5 carry data of X and 2 and 4 carry data of Y, in that order, and only the third is lost. State which data is delivered to the application before the lost data arrives again for (a) HTTP/2 over TCP and (b) HTTP/3 over QUIC with one stream per response.

   <details>
   <summary>Answer</summary>

   (a) TCP delivers only in sequence number order, so only the data of segments 1 and 2 is delivered. Segments 4 and 5 have arrived but wait in the receive buffer until segment 3 arrives again, so the rest of Y, which is unrelated to the loss, also stalls. (b) Stream Y is delivered in full because the data of packets 2 and 4 has all arrived in order. For stream X only the data of packet 1 is delivered, and the data of packet 5 waits until the data that was carried in packet 3 arrives again. The reason is that order must be guaranteed within one stream.

   </details>

3. **Connection migration:** A mobile phone that was receiving a video moves from Wi-Fi to a cellular network and its IP address changes. (a) Explain with the demultiplexing of Chapter 6 why a TCP connection cannot be kept. (b) State why a QUIC connection is kept. (c) State the limit the server observes before it finishes path validation of the new address and why. (d) What happens to the congestion window of the server after the migration?

   <details>
   <summary>Answer</summary>

   (a) A TCP connection socket is identified by the 4-tuple of source IP address, source port number, destination IP address, and destination port number. A segment whose source IP address has changed is not demultiplexed to the existing socket. (b) QUIC finds the connection by the connection ID in the packet header, so it recognizes the packets as belonging to the same connection even though the address has changed. (c) The server sends packets to the new address at once while it performs path validation, and until validation completes on receiving a PATH_RESPONSE frame with the same value, it sends at most three times the amount of data it has received from the new address. This prevents an attacker who spoofed the address from using the server to send a large amount of data to a host unrelated to the connection. (d) The capacity of the new path may differ from that of the old path, so the server resets its congestion control state to the initial values and starts again from slow start.

   </details>

4. **Requests to carry in 0-RTT:** A client that connects again wants to send (a) a GET request that reads a news article and (b) a POST request that transfers 100,000 won from an account. Choose the one that may be sent in 0-RTT, and explain the reason in relation to the nonce of Chapter 26.

   <details>
   <summary>Answer</summary>

   Only (a) is sent in 0-RTT. In Section 6.3 of Chapter 26, the connection replay attack was prevented because the nonce that the server sends fresh for each connection is reflected in the keys. The key for 0-RTT data is made before the server's reply, from the secret value of an earlier connection alone, so it does not depend on the server nonce of that connection. If an attacker copies the first packets and sends them again, the server may process the same request once more. Reading the article twice gives the same result, but if the transfer is processed twice, 200,000 won leaves the account. (b) is sent after the handshake is finished.

   </details>

5. **Loss detection:** A sender sent packets 10-16 in a row and only packet 11 was lost. The receiver sends an ACK frame each time it receives a packet. (a) With a packet threshold of 3, on the acknowledgment of which packet is packet 11 declared lost? (b) In which packet is the data of packet 11 sent again? (c) Explain, in comparison with Karn's algorithm of Chapter 8, why an RTT sample can be taken from the acknowledgment of that packet. (d) If the lost packet were not packet 11 but the last packet 16, how would the sender find out about the loss?

   <details>
   <summary>Answer</summary>

   (a) When the largest acknowledged number is 14, 14 - 11 = 3, so it is declared lost when packet 14 is acknowledged. The differences when packets 12 and 13 are acknowledged are 1 and 2. (b) Packet numbers are not reused, so it travels in the next number, packet 17. (c) In TCP a retransmitted segment has the same sequence number as the original, so it is ambiguous which transmission an acknowledgment refers to, and Karn's algorithm discards that sample. In QUIC an acknowledgment for packet 17 cannot be for packet 11, so the sample can be used as it is. (d) No packet after packet 16 will be acknowledged, so the two thresholds do not work. When the probe timeout expires, the sender sends one or two more packets, and when the acknowledgment for them arrives, it sees that packet 16 has not been acknowledged and declares it lost.

   </details>

6. **Streams and fairness:** An application P that uses one TCP connection and a browser Q share a bottleneck link of capacity R. Assuming, as in Section 9.3 of Chapter 9, that each unit of congestion control receives an equal share of the bottleneck bandwidth, find the share Q obtains when Q fetches six objects (a) over six parallel TCP connections and (b) over six streams of one QUIC connection.

   <details>
   <summary>Answer</summary>

   (a) There are 1 + 6 = 7 connections in total and each obtains R/7, so Q obtains 6R/7, about 0.86R. (b) Congestion control in QUIC is per connection, and the six streams share one congestion window. The units of congestion control are two, the TCP connection of P and the QUIC connection of Q, so Q obtains R/2. Increasing the number of streams does not increase the share taken from the bottleneck link.

   </details>

---

<br>

## References

1. A. Langley et al., "The QUIC Transport Protocol: Design and Internet-Scale Deployment," in *Proc. Conf. ACM Special Interest Group on Data Communication (SIGCOMM)*, 2017, pp. 183-196. [Online]. Available: https://doi.org/10.1145/3098822.3098842
2. E. Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3," RFC 8446, Aug. 2018. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8446
3. M. Bishop, Ed., "HTTP/3," RFC 9114, Jun. 2022. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9114
4. M. Thomson and T. Pauly, "Long-Term Viability of Protocol Extension Mechanisms," RFC 9170, Dec. 2021. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9170
5. J. Iyengar and M. Thomson, Eds., "QUIC: A UDP-Based Multiplexed and Secure Transport," RFC 9000, May 2021. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9000
6. M. Thomson and S. Turner, Eds., "Using TLS to Secure QUIC," RFC 9001, May 2021. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9001
7. M. Kühlewind and B. Trammell, "Applicability of the QUIC Transport Protocol," RFC 9308, Sep. 2022. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9308
8. J. Iyengar and I. Swett, Eds., "QUIC Loss Detection and Congestion Control," RFC 9002, May 2021. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9002
9. C. Krasic, M. Bishop, and A. Frindell, Ed., "QPACK: Field Compression for HTTP/3," RFC 9204, Jun. 2022. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9204
10. W3Techs, "Usage statistics of HTTP/3 for websites." Accessed: Dec. 16, 2026. [Online]. Available: https://w3techs.com/technologies/details/ce-http3
