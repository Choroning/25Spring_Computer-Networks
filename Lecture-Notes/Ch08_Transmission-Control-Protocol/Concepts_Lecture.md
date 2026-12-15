# Chapter 8 — Transmission Control Protocol (TCP)

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16
>
> Computer Networking: A Top-Down Approach, Kurose and Ross, Ch 3; TCP/IP Protocol Suite, Forouzan, Ch 15

> **Learning Objectives:**
> 1. Explain the services TCP provides (byte stream, full duplex, connection orientation, reliability) and each field of the segment header
> 2. Compute byte numbers, sequence numbers, and acknowledgment numbers, and apply the rules by which control segments consume sequence numbers
> 3. Explain the three-way handshake and connection termination together with the state transition diagram
> 4. Trace flow control with the receive window and explain the solutions to the silly window syndrome
> 5. Trace error-control scenarios by applying the ACK generation rules and the retransmission rules
> 6. Compute the estimated RTT, the RTT deviation, and the retransmission timeout, and apply Karn's algorithm and exponential backoff

---

## Table of Contents

- [1. The TCP Connection](#1-the-tcp-connection)
  - [1.1 Connection-Oriented, Full-Duplex, Point-to-Point Service](#11-connection-oriented-full-duplex-point-to-point-service)
  - [1.2 The Maximum Segment Size](#12-the-maximum-segment-size)
- [2. TCP Services](#2-tcp-services)
  - [2.1 Position of TCP and Process-to-Process Communication](#21-position-of-tcp-and-process-to-process-communication)
  - [2.2 Stream Delivery Service](#22-stream-delivery-service)
  - [2.3 Sending and Receiving Buffers and Segments](#23-sending-and-receiving-buffers-and-segments)
  - [2.4 Multiplexing and the Virtual Connection](#24-multiplexing-and-the-virtual-connection)
- [3. The Numbering System](#3-the-numbering-system)
  - [3.1 Byte Numbers](#31-byte-numbers)
  - [3.2 Sequence Numbers](#32-sequence-numbers)
  - [3.3 Acknowledgment Numbers](#33-acknowledgment-numbers)
- [4. Segment Format](#4-segment-format)
  - [4.1 Structure and Fields of the Header](#41-structure-and-fields-of-the-header)
  - [4.2 Control Flags](#42-control-flags)
  - [4.3 Checksum and Pseudoheader](#43-checksum-and-pseudoheader)
- [5. Connection Management](#5-connection-management)
  - [5.1 The Three-Way Handshake](#51-the-three-way-handshake)
  - [5.2 Simultaneous Open](#52-simultaneous-open)
  - [5.3 The SYN Flooding Attack and SYN Cookies](#53-the-syn-flooding-attack-and-syn-cookies)
  - [5.4 Data Transfer](#54-data-transfer)
  - [5.5 Pushing Data and Urgent Data](#55-pushing-data-and-urgent-data)
  - [5.6 Connection Termination](#56-connection-termination)
  - [5.7 Half-Close](#57-half-close)
  - [5.8 Connection Reset](#58-connection-reset)
- [6. State Transition Diagram](#6-state-transition-diagram)
  - [6.1 TCP States](#61-tcp-states)
  - [6.2 The Complete State Transition Diagram](#62-the-complete-state-transition-diagram)
  - [6.3 Scenario: Connection Establishment and Half-Close Termination](#63-scenario-connection-establishment-and-half-close-termination)
  - [6.4 The TIME-WAIT State](#64-the-time-wait-state)
  - [6.5 Other Scenarios](#65-other-scenarios)
- [7. Windows in TCP](#7-windows-in-tcp)
  - [7.1 Four Windows](#71-four-windows)
  - [7.2 The Send Window](#72-the-send-window)
  - [7.3 The Receive Window](#73-the-receive-window)
- [8. Flow Control](#8-flow-control)
  - [8.1 Data Flow and Flow-Control Feedback](#81-data-flow-and-flow-control-feedback)
  - [8.2 Opening, Closing, and Shrinking Windows](#82-opening-closing-and-shrinking-windows)
  - [8.3 An Example of Flow Control](#83-an-example-of-flow-control)
  - [8.4 Prohibiting the Shrinking of the Send Window](#84-prohibiting-the-shrinking-of-the-send-window)
  - [8.5 Window Shutdown and Probe Segments](#85-window-shutdown-and-probe-segments)
  - [8.6 Silly Window Syndrome](#86-silly-window-syndrome)
- [9. Error Control](#9-error-control)
  - [9.1 Types of Errors and Three Tools](#91-types-of-errors-and-three-tools)
  - [9.2 ACK Generation Rules](#92-ack-generation-rules)
  - [9.3 Retransmission and Out-of-Order Segments](#93-retransmission-and-out-of-order-segments)
  - [9.4 Fast Retransmit](#94-fast-retransmit)
  - [9.5 Error-Control Scenarios Viewed Through the ACK Rules](#95-error-control-scenarios-viewed-through-the-ack-rules)
  - [9.6 Simplified FSMs of the Sender and Receiver](#96-simplified-fsms-of-the-sender-and-receiver)
  - [9.7 TCP Compared with GBN and SR](#97-tcp-compared-with-gbn-and-sr)
- [10. RTT Estimation and Timers](#10-rtt-estimation-and-timers)
  - [10.1 RTT Samples](#101-rtt-samples)
  - [10.2 Estimated RTT](#102-estimated-rtt)
  - [10.3 RTT Deviation and the Retransmission Timeout](#103-rtt-deviation-and-the-retransmission-timeout)
  - [10.4 A Computation Example](#104-a-computation-example)
  - [10.5 Karn's Algorithm and Exponential Backoff](#105-karns-algorithm-and-exponential-backoff)
  - [10.6 Persistence, Keepalive, and TIME-WAIT Timers](#106-persistence-keepalive-and-time-wait-timers)
- [11. Options](#11-options)
  - [11.1 Classification of Options](#111-classification-of-options)
  - [11.2 The Maximum-Segment-Size Option](#112-the-maximum-segment-size-option)
  - [11.3 The Window-Scale-Factor Option](#113-the-window-scale-factor-option)
  - [11.4 The Timestamp Option](#114-the-timestamp-option)
  - [11.5 The SACK-Permitted and SACK Options](#115-the-sack-permitted-and-sack-options)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. The TCP Connection

**TCP (Transmission Control Protocol)** is the Internet's connection-oriented, reliable transport-layer protocol. To provide reliable data transfer, TCP uses the principles covered in Chapter 7: error detection, retransmissions, cumulative acknowledgments, timers, and header fields for sequence and acknowledgment numbers.

### 1.1 Connection-Oriented, Full-Duplex, Point-to-Point Service

TCP is said to be connection-oriented because, before one application process can begin to send data to another, the two processes must first "handshake" with each other. That is, they exchange preliminary segments to establish the parameters of the ensuing data transfer, and in the process both sides initialize many TCP state variables associated with the connection.

A TCP connection is not an end-to-end TDM or FDM circuit as in a circuit-switched network. It is a logical connection whose common state resides only in the TCPs of the two communicating end systems. Because the TCP protocol runs only in the end systems and not in the intermediate network elements (routers and link-layer switches), the intermediate elements do not maintain TCP connection state. In fact, the intermediate routers are completely oblivious to TCP connections; they see datagrams, not connections.

- **Full-duplex service.** If there is a TCP connection between process A on one host and process B on another host, application-layer data can flow from A to B at the same time as it flows from B to A.
- **Point-to-point service.** A TCP connection is always between a single sender and a single receiver. Multicasting, the transfer of data from one sender to many receivers in a single send operation, is not possible with TCP.

### 1.2 The Maximum Segment Size

The maximum amount of data that can be placed in a segment is limited by the maximum segment size.

> **Definition:** The **maximum segment size (MSS)** is the maximum number of bytes of application-layer data that one TCP segment can carry. It is the maximum size of the data part, not of the whole segment including headers.

The MSS is typically set by first determining the length of the largest link-layer frame the local sending host can send, the **maximum transmission unit (MTU)**, and then setting the MSS so that a TCP segment encapsulated in an IP datagram, plus the TCP/IP header length (typically 40 bytes), fits into a single link-layer frame. Ethernet and PPP have an MTU of 1,500 bytes, so a typical value of MSS is as follows.

```math
\text{MSS} = 1500 - 20 \ (\text{IP header}) - 20 \ (\text{TCP header}) = 1460 \text{ bytes}
```

Approaches have also been proposed for discovering the path MTU, the largest frame that can be sent on every link from source to destination, and setting the MSS from it (Chapter 11). According to Forouzan, if the other party does not define the MSS, the default value is 536 bytes (Section 11.2).

---

<br>

## 2. TCP Services

### 2.1 Position of TCP and Process-to-Process Communication

Like UDP, TCP lies between the application layer and the network layer and serves as the intermediary between application programs and network operations (Figure 2 of Chapter 6). Like UDP, TCP also provides process-to-process communication using port numbers. The well-known ports used by TCP are listed in Table 3 of Chapter 6 (FTP 20 and 21, TELNET 23, SMTP 25, DNS 53, HTTP 80, and so on).

### 2.2 Stream Delivery Service

TCP, unlike UDP, is a stream-oriented protocol. In UDP, a process sends messages with predefined boundaries to UDP, and UDP adds its own header to each message and delivers it to IP. Each message from the process becomes one user datagram and eventually one IP datagram, and neither IP nor UDP recognizes any relationship between the datagrams.

> **Definition:** A **byte-stream service** is a delivery service in which the sending process delivers data as a flow of bytes and the receiving process obtains data as a flow of bytes, with no message boundaries preserved in between.

TCP creates an environment in which the two processes seem to be connected by an imaginary "tube" that carries their bytes across the Internet. The sending process produces (writes) the stream of bytes into the tube, and the receiving process consumes (reads) it.

### 2.3 Sending and Receiving Buffers and Segments

Because the sending and receiving processes may not write or read data at the same rate, TCP needs buffers for storage. There is one sending buffer and one receiving buffer for each direction, and these buffers are also needed for TCP's flow- and error-control mechanisms (Sections 8 and 9). One way to implement a buffer is a circular array of 1-byte locations.

![Figure 1. TCP's circular sending and receiving buffers and the segments made from the bytes in the buffers](../../images/Ch08_Chap15_p05.png)

*Figure 1. TCP's circular sending and receiving buffers and the segments made from the bytes in the buffers*

Figure 1 shows the movement of data in one direction.

- The **sending buffer** has three types of chambers. The white chambers are empty and can be filled by the sending process (producer). The colored chambers (Sent) hold bytes that have been sent but not yet acknowledged; the TCP sender keeps these bytes in the buffer until it receives an acknowledgment. The gray chambers (Not sent) hold bytes to be sent by the TCP. TCP may, however, be able to send only part of them because of the slowness of the receiving process or congestion in the network (Section 8 and Chapter 9). After the bytes in the colored chambers are acknowledged, the chambers are recycled and available to the sending process again, which is why the buffer is drawn as a circle.
- The operation of the **receiving buffer** is simpler. The white chambers are empty and will be filled by bytes received from the network, and the colored chambers (Not read) hold received bytes that the receiving process has not yet read. When the receiving process reads a byte, the chamber is recycled and becomes empty.

Although buffering handles the disparity between the speeds of production and consumption, one more step is needed before data can be sent. The IP layer, the service provider for TCP, must send data in packets, not as a stream of bytes. At the transport layer, TCP groups a number of bytes together into a packet called a **segment**. TCP adds a header to each segment for control purposes and delivers the segment to the IP layer, where it is encapsulated in an IP datagram and transmitted. This entire operation is invisible to the receiving process. Segments may arrive out of order, be lost, or be corrupted and resent, but all of this is handled by the TCP receiver, and the receiving application process is unaware of it. Segments are not necessarily all the same size; in reality they carry hundreds or thousands of bytes.

### 2.4 Multiplexing and the Virtual Connection

Like UDP, TCP performs multiplexing at the sender and demultiplexing at the receiver. Because TCP is connection-oriented, however, a connection must be established for each pair of processes, and connection sockets are identified by four-tuples (Chapter 6).

A TCP connection is virtual, not physical: TCP uses the services of IP, a connectionless protocol, to deliver individual segments, but it controls the connection itself. If a segment is lost or corrupted, TCP retransmits it, and if a segment arrives out of order, TCP holds it until the missing segments arrive; IP is unaware of both.

---

<br>

## 3. The Numbering System

Although the TCP software keeps track of the segments being transmitted or received, there is no field for a segment number in the segment header. Instead, there are two fields called the sequence number and the acknowledgment number, and unlike frame numbers at the data link layer, these numbers refer to **bytes**, not segments. They are used for flow control and error control.

### 3.1 Byte Numbers

TCP numbers all data bytes (octets) transmitted in a connection, and the numbering is independent in each direction. When TCP receives bytes of data from a process, it stores them in the sending buffer and numbers them. The numbering does not necessarily start from 0.

> **Definition:** The **initial sequence number (ISN)** is a 32-bit number that each side chooses at random when a connection is established and uses to start numbering the byte stream it will send. Its value ranges from 0 to $`2^{32} - 1`$.

For example, if the numbering starts at 1,057 and the data to be sent is 6,000 bytes, the bytes are numbered from 1,057 to 7,056. Both sides of a connection choose the ISN at random to minimize the possibility that a segment still present in the network from an earlier, already-terminated connection between the same two hosts (using the same port numbers) is mistaken for a valid segment of a later connection. Properly randomizing the ISN is also important for avoiding security attacks that predict sequence numbers.

### 3.2 Sequence Numbers

After numbering the bytes, TCP assigns a sequence number to each segment it sends.

> **Key Point:** The value in the sequence number field of a segment is the number assigned to the first data byte contained in that segment.

For example, suppose a TCP connection is transferring a file of 5,000 bytes, the first byte is numbered 10,001, and the data are sent in five segments of 1,000 bytes each. The sequence number of each segment is as follows.

| Segment | Sequence number | Byte range |
|:-----|:-----|:-----|
| Segment 1 | 10,001 | 10,001-11,000 |
| Segment 2 | 11,001 | 11,001-12,000 |
| Segment 3 | 12,001 | 12,001-13,000 |
| Segment 4 | 13,001 | 13,001-14,000 |
| Segment 5 | 14,001 | 14,001-15,000 |

*Table 1. Sequence numbers of the segments when a 5,000-byte file is sent 1,000 bytes at a time*

When a segment carries a combination of data and control information (piggybacking), it uses a sequence number. A segment that carries no user data does not logically define a sequence number; the field is there, but its value is not valid. However, some segments that carry only control information, those used for connection establishment, termination, or abortion, need a sequence number to allow an acknowledgment from the receiver. Each of these segments consumes one sequence number as though it carried one byte, even though it carries no actual data (Section 5).

### 3.3 Acknowledgment Numbers

TCP is full duplex, so once a connection is established both parties can send and receive data at the same time. Each party usually starts numbering its bytes from a different number. The sequence number in each direction is the number of the first byte carried by the segment, and each party uses an acknowledgment number to confirm the bytes it has received.

> **Key Point:** The value of the acknowledgment field in a segment is the number of the next byte the party sending that segment expects to receive. The acknowledgment number is cumulative.

Cumulative means that the party takes the number of the last byte it has received safe and sound, adds 1 to it, and announces the sum as the acknowledgment number. For example, if a party uses 5,643 as an acknowledgment number, it has received all bytes from the beginning up to 5,642. Because the first byte number does not have to start from 0, this does not mean that it has received 5,642 bytes.

---

<br>

## 4. Segment Format

### 4.1 Structure and Fields of the Header

The unit of data transfer between two devices using TCP is a segment. A segment consists of a 20- to 60-byte header followed by data from the application program. The header is 20 bytes without options and up to 60 bytes with options. The MSS limits the maximum size of the data field.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Source port address      |    Destination port address   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Acknowledgment number                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  HLEN | Unused|C|E|U|A|P|R|S|F|          Window size          |
|       |       |W|C|R|C|S|S|Y|I|                               |
|       |       |R|E|G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Options and padding (0-40 bytes)              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

*Figure 2. Header format of a TCP segment*

| Field | Size | Description |
|:-----|:-----|:-----|
| Source port address | 16 bits | Port number of the application program in the host sending the segment; the same role as the source port in the UDP header |
| Destination port address | 16 bits | Port number of the application program in the host receiving the segment |
| Sequence number | 32 bits | Number assigned to the first byte of data in this segment; during connection establishment each side creates an ISN with a random number generator |
| Acknowledgment number | 32 bits | Byte number that the sender of this segment expects to receive next from the other party; x + 1 if bytes up to x of the other party have been received |
| Header length (HLEN) | 4 bits | Length of the TCP header in 4-byte words; the value is 5 (20 bytes) to 15 (60 bytes) |
| Reserved | 6 bits | Reserved for future use; two of these bits are now used as the CWR and ECE flags |
| Control | 6 bits (8 bits with CWR and ECE) | Flags for flow control, connection establishment and termination, connection abortion, and the mode of data transfer (Section 4.2) |
| Window size | 16 bits | Number of bytes the receiver can accept, that is, the receive window rwnd; at most 65,535 bytes, which the window scale option can extend (Section 11.3) |
| Checksum | 16 bits | Computed in the same way as for UDP, but its use is mandatory, and the protocol value in the pseudoheader is 6 (Section 4.3) |
| Urgent pointer | 16 bits | Valid only when the URG flag is set; a value that, added to the sequence number, gives the number of the last urgent byte in the data section (Section 5.5) |
| Options | 0-40 bytes | MSS, window scale factor, timestamp, SACK, and so on (Section 11) |

*Table 2. Fields of the TCP header*

The header length field makes it possible to interpret headers whose length varies because of options. For example, if the HLEN field is `0101`, the header is 5 × 4 = 20 bytes with no options; if it is `1000`, the header is 8 × 4 = 32 bytes, so there are 12 bytes of options and padding. Typically the options field is empty, so the typical TCP header is 20 bytes long.

### 4.2 Control Flags

The control field consists of flags, one or more of which can be set at a time. The textbook by Forouzan describes 6 bits (URG, ACK, PSH, RST, SYN, FIN), and the textbook by Kurose and Ross shows 8 bits, adding CWR and ECE, which are used for explicit congestion notification.

| Flag | Name | Meaning |
|:-----|:-----|:-----|
| CWR | Congestion Window Reduced | The sender announces that it has reduced its congestion window (ECN in Chapter 9) |
| ECE | ECN-Echo | The receiver echoes the network's congestion indication back to the sender (ECN in Chapter 9) |
| URG | Urgent | The urgent pointer field is valid |
| ACK | Acknowledgment | The acknowledgment number field is valid |
| PSH | Push | The receiver should pass the data to the upper layer immediately |
| RST | Reset | Reset (abort) the connection |
| SYN | Synchronize | Synchronize sequence numbers during connection establishment |
| FIN | Finish | Terminate the connection; the sender has no more data to send |

*Table 3. Control flags of the TCP header*

### 4.3 Checksum and Pseudoheader

The TCP checksum is computed by the same procedure as the UDP checksum of Chapter 6, with a pseudoheader serving the same purpose prepended to the segment. The value of the protocol field in the TCP pseudoheader is 6. The checksum is optional in UDP but mandatory in TCP.

---

<br>

## 5. Connection Management

Connection-oriented transmission in TCP has three phases: connection establishment, data transfer, and connection termination. All the segments of a connection are sent over one virtual path, which facilitates acknowledgment and the retransmission of damaged or lost segments.

### 5.1 The Three-Way Handshake

TCP transmits data in full-duplex mode, so when two TCPs are connected, they can send segments to each other simultaneously. This implies that each party must initialize communication and get approval from the other party before any data are transferred.

> **Definition:** The **three-way handshake** is the procedure for establishing a TCP connection in which three segments, the client's SYN, the server's SYN+ACK, and the client's ACK, are exchanged to synchronize the initial sequence numbers of both sides and confirm each other's approval of the connection.

The process starts with the server. The server program tells its TCP that it is ready to accept a connection; this request is called a **passive open**. Although the server TCP is ready to accept a connection from any machine in the world, it cannot make the connection itself. The client program issues an **active open**, telling its TCP to connect to a particular open server. TCP can now start the three-way handshake.

```mermaid
sequenceDiagram
    participant CP as Client process
    participant C as Client TCP
    participant S as Server TCP
    participant SP as Server process
    SP->>S: passive open
    CP->>C: active open
    C->>S: SYN, seq = 8000
    S->>C: SYN + ACK, seq = 15000, ack = 8001, rwnd = 5000
    Note over C: connection opened
    C->>S: ACK, seq = 8001, ack = 15001, rwnd = 10000
    Note over S: connection opened
```

*Figure 3. Connection establishment with the three-way handshake*

The time line in Figure 3 shows, of each segment's header fields, only those needed to understand the phase: the sequence number, the acknowledgment number, the control flags that are set, and the window size (rwnd, the receive window) where relevant.

1. **SYN.** The client sends the first segment, with only the SYN flag set, to synchronize sequence numbers. The client chooses a random number as its first sequence number (the ISN, 8000 in this example). This segment contains no acknowledgment number and defines no window size, because a window size makes sense only when a segment includes an acknowledgment. It can include some options (Section 11). The SYN segment is a control segment and carries no data, but it consumes one sequence number: when data transfer starts, numbering begins at the ISN plus 1, as though the SYN segment carried one imaginary byte.
2. **SYN + ACK.** The server sends the second segment, with the SYN and ACK flags set. As a SYN segment for the other direction, it initializes the sequence number for the bytes sent from the server to the client (15000 in this example). As an acknowledgment, it shows the next sequence number the server expects from the client (8001, the client's ISN plus 1). Because it contains an acknowledgment, it also defines the receive window size to be used by the client (rwnd = 5000).
3. **ACK.** The client sends the third segment, acknowledging the second segment with the ACK flag and the acknowledgment number 15001, the server's ISN plus 1. It also defines the window size to be used by the server (rwnd = 10000). In general this segment carries no data and consumes no sequence number, so its sequence number (8001) is the one that the client's first data byte will use. Some implementations allow the third segment to carry the first chunk of data from the client.

> **Key Point:** A SYN segment cannot carry data, but it consumes one sequence number. A SYN + ACK segment cannot carry data, but it also consumes one sequence number. An ACK segment, if it carries no data, consumes no sequence number.

Three segments are needed to establish a connection because each side of a two-way communication must announce its own ISN (SYN) and get confirmation that the other side received that ISN (ACK). Combining the server's ACK and the server's SYN into one segment turns the four packets of Figure 9 in Chapter 6 into three segments.

> **Note:** **Sequence numbers of segments that carry no data.** Forouzan's figures give a segment that carries no data the last sequence number its sender has already used (seq: 8000 for the third segment of the handshake), whereas Kurose and Ross give it the next sequence number its sender will use (8001). The figures in these notes all follow Kurose and Ross. Under either convention a segment without data consumes no sequence number, so the first data segment carries 8001 in both.

### 5.2 Simultaneous Open

In a rare situation, both processes may issue an active open. In this case both TCPs send SYN segments to each other, each sends a SYN + ACK segment when it receives the other's SYN, and one single connection is established between them. Because both SYN segments must be in transit at the same time, the two applications must issue active opens at almost the same moment, so this is unlikely to happen in practice. There is then no client or server; the communication is between two peers that know their local port numbers. Both TCPs go through the SYN-SENT and SYN-RCVD states before reaching the ESTABLISHED state (Section 6), and four segments are exchanged to establish the connection.

### 5.3 The SYN Flooding Attack and SYN Cookies

The connection-establishment procedure of TCP is susceptible to a serious security problem called the SYN flooding attack.

> **Definition:** A **SYN flooding attack** is a denial-of-service (DoS) attack in which the attacker sends many SYN segments to a server without completing the third step of the three-way handshake, so that the server's connection resources are all allocated to half-open connections and legitimate clients cannot connect.

> **Definition:** A **transmission control block (TCB)** is the structure in which TCP holds the information about one connection: the state of the connection, the IP addresses and port numbers of both ends, the windows and sequence numbers, the RTT and time-out values, and the location of the buffers. TCP keeps one TCB for each connection.

One or more malicious attackers send a large number of SYN segments to a server, faking the source IP addresses in the datagrams so that each appears to come from a different client. The server, assuming that the clients are issuing active opens, allocates the necessary resources, such as creating a TCB and setting timers, and then sends SYN + ACK segments to the fake clients, which are lost. While the server waits for the third leg of the handshake, the resources remain allocated without being used. If the number of SYN segments is large during a short period, the server eventually runs out of resources and cannot accept connection requests from valid clients. If the client does not send the ACK of the third step, the server eventually (often after a minute or more) terminates the half-open connection and reclaims the resources.

Some TCP implementations have strategies to alleviate the effect of a SYN attack. Some impose a limit on connection requests during a specified period, and others filter out datagrams coming from unwanted source addresses. An effective defense, now deployed in most major operating systems, is **SYN cookies**, which postpone resource allocation until the server can verify that the connection request comes from a valid IP address.

With SYN cookies, a server that receives a SYN does not create a half-open connection. Instead it computes its initial sequence number, the cookie, as a hash function of the source and destination IP addresses and port numbers of the SYN and a secret number known only to the server, sends it in the SYN + ACK, and keeps no state. A legitimate client returns an ACK whose acknowledgment number is the cookie plus one. The server recomputes the hash from the addresses and port numbers in the ACK and the secret number, and only if the result plus one equals the acknowledgment number does it create the connection and its socket. A SYN that is never followed by an ACK therefore consumes no resources at the server.

### 5.4 Data Transfer

After the connection is established, bidirectional data transfer can take place. The client and the server can send data and acknowledgments in both directions, and data traveling in the same direction as an acknowledgment are carried in the same segment; that is, the acknowledgment is piggybacked on the data.

```mermaid
sequenceDiagram
    participant CP as Client process
    participant C as Client TCP
    participant S as Server TCP
    participant SP as Server process
    Note over C,S: Connection establishment (Figure 3)
    CP->>C: send request
    C->>S: ACK, PSH, seq = 8001, ack = 15001, data bytes 8001-9000
    S->>SP: receive
    CP->>C: send request
    C->>S: ACK, PSH, seq = 9001, ack = 15001, data bytes 9001-10000
    S->>SP: receive
    SP->>S: send request
    S->>C: ACK, seq = 15001, ack = 10001, data bytes 15001-17000
    C->>S: ACK, seq = 10001, ack = 17001, rwnd = 10000
    Note over C,S: Connection termination
```

*Figure 4. Data transfer after connection establishment*

In Figure 4, after the connection is established, the client sends 2,000 bytes of data in two segments, and the server sends 2,000 bytes in one segment. The client sends one more segment. The first three segments carry both data and acknowledgments, but the last segment carries only an acknowledgment because there is no more data to send. The data segments sent by the client have the PSH (push) flag set so that the server TCP tries to deliver the data to the server process as soon as they are received. The segment from the server does not set the push flag, and most TCP implementations have the option to set it or not.

Checking the sequence and acknowledgment numbers: the client's first data segment carries 1,000 bytes starting at 8001, right after the ISN 8000 (8001-9000), so the sequence number of the second segment is 9001. The server has received up to byte 10000, so it sends acknowledgment number 10001. The server's data are 2,000 bytes starting at 15001, right after the server ISN 15000 (15001-17000), so the client's last acknowledgment number is 17001. The last segment has no data and consumes no sequence number; its sequence number 10001 is the number of the next byte the client will send.

### 5.5 Pushing Data and Urgent Data

**Pushing data.** TCP normally buffers data at both ends: the sending TCP chooses when to make a segment, and the receiving TCP delivers data to the application when it is convenient. An interactive application that sends a keystroke and needs an immediate response cannot accept these delays, so it can request a push operation. The sending TCP then creates a segment and sends it immediately without waiting for the window to be filled, and it sets the PSH bit to tell the receiving TCP to deliver the data to the receiving application as soon as possible. Most TCP implementations, however, ignore such requests and decide for themselves whether to use this feature.

**Urgent data.** When an application needs some bytes to be treated in a special way by the application at the other end, it tells the sending TCP that the data is urgent. The sending TCP creates a segment with the URG bit set, inserts the urgent data at the beginning of the segment, and uses the urgent pointer field to define where the urgent data ends. Adding the value of the urgent pointer to the sequence number gives the number of the last urgent byte. For example, if the sequence number is 3001 and the urgent pointer is 99, the 100 bytes 3001-3100 are urgent data. The receiving TCP informs the receiving application, which decides what action to take. Urgent data is not a priority service; apart from being marked, it is delivered in order like the rest of the byte stream. Kurose and Ross add that in practice the PSH flag, the URG flag, and the urgent pointer are not used.

### 5.6 Connection Termination

Either of the two parties involved in exchanging data (client or server) can close the connection, although it is usually initiated by the client. When a connection ends, the "resources" in the hosts, the buffers and variables, are deallocated. Most implementations today allow two options for connection termination: a three-way handshake and a four-way handshake with a half-close option.

**Termination with a three-way handshake.**

```mermaid
sequenceDiagram
    participant CP as Client process
    participant C as Client TCP
    participant S as Server TCP
    participant SP as Server process
    CP->>C: active close
    C->>S: FIN, seq = x, ack = y
    S->>SP: passive close notification
    S->>C: FIN + ACK, seq = y, ack = x + 1
    Note over C: connection closed
    C->>S: ACK, seq = x + 1, ack = y + 1
    Note over S: connection closed
```

*Figure 5. Connection termination with a three-way handshake*

1. In a common situation, the client TCP, after receiving a close command from the client process, sends the first segment, a FIN segment with the FIN flag set. The FIN segment can include the last chunk of data sent by the client, or it can be just a control segment, as in Figure 5. If it is only a control segment, it consumes only one sequence number.
2. The server TCP, after receiving the FIN segment, informs its process of the situation and sends the second segment, a FIN + ACK segment, to confirm the receipt of the client's FIN and at the same time to announce the closing of the connection in the other direction. This segment can also contain the last chunk of data from the server; if it does not carry data, it consumes only one sequence number.
3. The client TCP sends the last segment, an ACK segment, to confirm the receipt of the server's FIN segment. Its acknowledgment number is the sequence number of the server's FIN segment plus one. This segment cannot carry data and consumes no sequence number.

### 5.7 Half-Close

> **Definition:** A **half-close** closes only one direction of a TCP connection, so that one end stops sending data while it can still receive data.

Either the server or the client can issue a half-close request. It is used when the server needs all the data before processing can begin. Sorting is a good example. When the client sends data to the server to be sorted, the server needs to receive all the data before sorting can start. The client, after sending all the data, can therefore close the connection in the client-to-server direction. The server-to-client direction, however, must remain open to return the sorted data, and since the server still needs time to sort after receiving the data, its outbound direction must remain open.

```mermaid
sequenceDiagram
    participant CP as Client process
    participant C as Client TCP
    participant S as Server TCP
    participant SP as Server process
    CP->>C: active close
    C->>S: FIN, seq = x, ack = y
    S->>C: ACK, seq = y, ack = x + 1
    Note over C: client-to-server direction closed
    S->>C: data segments from server to client
    C->>S: acknowledgments from client to server
    SP->>S: passive close
    S->>C: FIN, seq = z, ack = x + 1
    C->>S: ACK, seq = x + 1, ack = z + 1
    Note over S: connection closed
```

*Figure 6. Half-close*

After the half-close, data can travel from the server to the client and acknowledgments from the client to the server, but the client cannot send any more data to the server. Looking at the sequence numbers, the server's second segment (the ACK) carries no data and consumes no sequence number. The server's data segments carry bytes starting at y, and the sequence number z of the FIN the server sends after all its data is the number following the last data byte it sent. The sequence number of the client's last ACK is x + 1, because the client's FIN consumed x and no sequence numbers are consumed in that direction during data transfer. This termination with four segments, FIN, ACK, FIN, and ACK, is the four-way handshake.

### 5.8 Connection Reset

TCP at one end may deny a connection request, abort an existing connection, or terminate an idle connection. All of these are done with the RST (reset) flag.

- **Denying a connection.** If the TCP on one side requests a connection to a port on which no process is accepting connections, the TCP on the other side sends a segment with its RST bit set to deny the request (Section 6.5).
- **Aborting a connection.** One TCP may want to abort an existing connection because of an abnormal situation; it can send an RST segment to close the connection.
- **Terminating an idle connection.** The TCP on one side may discover that the TCP on the other side has been idle for a long time and send an RST segment to end the connection. The process is the same as aborting a connection.

> **Note:** **Three outcomes of port scanning.** A port scanner such as nmap sends a TCP SYN segment to a port of a target host. (1) A SYN + ACK segment in return means that an application is running on that port. (2) An RST segment means that the SYN reached the host but no application is running on that port. (3) No reply means that the SYN was probably blocked by a firewall (Chapter 26) on the path.

---

<br>

## 6. State Transition Diagram

To keep track of all the different events happening during connection establishment, connection termination, and data transfer, TCP is specified as a finite state machine (Chapter 6).

### 6.1 TCP States

| State | Description |
|:-----|:-----|
| CLOSED | No connection exists |
| LISTEN | Passive open received; waiting for SYN |
| SYN-SENT | SYN sent; waiting for ACK |
| SYN-RCVD | SYN + ACK sent; waiting for ACK |
| ESTABLISHED | Connection established; data transfer in progress |
| FIN-WAIT-1 | First FIN sent; waiting for ACK |
| FIN-WAIT-2 | ACK to first FIN received; waiting for second FIN |
| CLOSE-WAIT | First FIN received, ACK sent; waiting for the application to close |
| TIME-WAIT | Second FIN received, ACK sent; waiting for the 2MSL time-out |
| LAST-ACK | Second FIN sent; waiting for ACK |
| CLOSING | Both sides decided to close simultaneously |

*Table 4. TCP states*

### 6.2 The Complete State Transition Diagram

Figure 7 is the state transition diagram that combines the two FSMs used by the TCP client and server into one. Each transition carries two strings, "input / output": the first is what TCP receives and the second is what TCP sends, with Λ written when nothing is sent. The textbook by Forouzan distinguishes, by line style, the transitions a server normally goes through, the transitions a client normally goes through, and transitions for special situations, but in some situations a server goes through a client's transition or vice versa.

```mermaid
stateDiagram-v2
    state "CLOSED" as CLOSED
    state "LISTEN" as LISTEN
    state "SYN-SENT" as SYN_SENT
    state "SYN-RCVD" as SYN_RCVD
    state "ESTABLISHED" as EST
    state "FIN-WAIT-1" as FW1
    state "FIN-WAIT-2" as FW2
    state "CLOSING" as CLOSING
    state "TIME-WAIT" as TW
    state "CLOSE-WAIT" as CW
    state "LAST-ACK" as LA
    [*] --> CLOSED
    CLOSED --> LISTEN: passive open / Λ
    CLOSED --> SYN_SENT: active open / SYN
    LISTEN --> SYN_RCVD: SYN / SYN + ACK
    LISTEN --> SYN_SENT: send / SYN
    LISTEN --> CLOSED: close / Λ
    SYN_SENT --> SYN_RCVD: SYN / SYN + ACK (simultaneous open)
    SYN_SENT --> EST: SYN + ACK / ACK
    SYN_SENT --> CLOSED: close, time-out, or RST / Λ
    SYN_RCVD --> EST: ACK / Λ
    SYN_RCVD --> LISTEN: RST / Λ
    SYN_RCVD --> CLOSED: time-out / RST
    SYN_RCVD --> FW1: close / FIN
    EST --> FW1: close / FIN
    EST --> CW: FIN / ACK
    FW1 --> FW2: ACK / Λ
    FW1 --> CLOSING: FIN / ACK (simultaneous close)
    FW1 --> TW: FIN + ACK / ACK (three-way termination)
    FW2 --> TW: FIN / ACK
    CLOSING --> TW: ACK / Λ
    TW --> CLOSED: time-out (2MSL)
    CW --> LA: close / FIN
    LA --> CLOSED: ACK / Λ
```

*Figure 7. TCP state transition diagram*

The state marked ESTABLISHED is in fact two different sets of states, for flow and error control, that the client and the server go through to transfer data (Section 9.6).

> **Note:** In the figure of Forouzan, the transition from LISTEN back to CLOSED is labeled "RST / -". In the TCP specification, however, a TCP in the LISTEN state ignores an incoming RST, and a close command from the application deletes the TCB and returns the TCP to CLOSED [1]. Figure 7 therefore labels this transition "close / Λ".

### 6.3 Scenario: Connection Establishment and Half-Close Termination

The following time line shows a scenario in which the server process issues a passive open and a passive close and the client process issues an active open and an active close. Using the half-close termination shows more states.

```mermaid
sequenceDiagram
    participant CP as Client process
    participant C as Client TCP
    participant S as Server TCP
    participant SP as Server process
    Note over C: CLOSED
    SP->>S: passive open
    Note over S: CLOSED to LISTEN
    CP->>C: active open
    C->>S: SYN
    Note over C: SYN-SENT
    S->>C: SYN + ACK
    Note over S: SYN-RCVD
    C->>S: ACK
    Note over C: ESTABLISHED
    Note over S: ESTABLISHED
    Note over C,S: Data transfer
    CP->>C: active close
    C->>S: FIN
    Note over C: FIN-WAIT-1
    S->>SP: inform process (EOF)
    S->>C: ACK
    Note over S: CLOSE-WAIT
    Note over C: FIN-WAIT-2
    Note over C,S: Data transfer from server to client (half-close)
    SP->>S: passive close
    S->>C: FIN
    Note over S: LAST-ACK
    C->>S: ACK
    Note over C: TIME-WAIT (2MSL timer)
    Note over S: CLOSED
    Note over C: CLOSED after the time-out
```

*Figure 8. State changes of the client and server in connection establishment and half-close termination*

Figure 8 traces the states of both ends. The server's passive open must come before the client's active open. Because this is a half-close, the server in the CLOSE-WAIT state can still send data and receive acknowledgments until its application issues a close command. On receiving the server's FIN, the client goes to the TIME-WAIT state and sets a timer with a time-out value of twice the maximum segment lifetime (MSL).

### 6.4 The TIME-WAIT State

> **Definition:** The **maximum segment lifetime (MSL)** is the maximum time a TCP segment can exist in the Internet before it is dropped. A TCP segment is encapsulated in an IP datagram with a limited lifetime (TTL), so when the IP datagram is dropped, the segment inside is dropped as well.

According to Forouzan, the common value for the MSL is between 30 seconds and 1 minute. Kurose and Ross explain that the time spent in the TIME_WAIT state is implementation-dependent, with typical values of 30 seconds, 1 minute, and 2 minutes. There are two reasons for the existence of the TIME-WAIT state.

1. **To guard against the loss of the last ACK.** If the last ACK segment is lost, the server TCP, which has set a timer for its last FIN, assumes that its FIN was lost and resends it. If the client goes to the CLOSED state and closes the connection before the 2MSL timer expires, it never receives this resent FIN, and consequently the server never receives the final ACK and cannot close the connection. The 2MSL timer makes the client wait long enough for an ACK to be lost (one MSL) and a FIN to arrive (another MSL). If a new FIN arrives during the TIME-WAIT state, the client sends a new ACK and restarts the 2MSL timer.
2. **To keep duplicate segments of one connection from appearing in the next.** Suppose a client and a server close a connection and shortly afterward open a connection with the same socket addresses (the same source and destination IP addresses and the same source and destination port numbers). This new connection is called an incarnation of the old one. If not enough time passes between the two connections, a duplicate segment from the previous connection may arrive in the new connection and be interpreted as belonging to it. To prevent this, TCP requires that an incarnation cannot occur until 2MSL has elapsed. Some implementations, however, ignore this rule if the initial sequence number of the incarnation is greater than the last sequence number used in the previous connection.

### 6.5 Other Scenarios

**Termination with a three-way handshake.** Three-way handshakes are common in both connection establishment and termination. When the client issues a close after data transfer, the client TCP sends a FIN and goes to the FIN-WAIT-1 state. The server TCP, on receiving the FIN, sends all queued data to the server with a virtual EOF marker meaning that the connection must be closed, and goes to the CLOSE-WAIT state, but it postpones acknowledging the received FIN until it receives a passive close from its process. After receiving the passive close, it sends a FIN + ACK segment to the client and goes to the LAST-ACK state to wait for the final ACK. The client skips the FIN-WAIT-2 state and goes directly to the TIME-WAIT state (the transition from FIN-WAIT-1 to TIME-WAIT in Figure 7). The rest is the same as the four-way handshake.

**Simultaneous close.** In this uncommon but possible situation, both ends issue an active close. Both TCPs go to the FIN-WAIT-1 state and send FIN segments that are in transit simultaneously. On receiving the FIN, each end goes to the CLOSING state and sends an ACK. The CLOSING state takes the place of FIN-WAIT-2 or CLOSE-WAIT in a common scenario. After receiving the ACK, each end moves to the TIME-WAIT state. Since each end has sent an ACK that may get lost, the TIME-WAIT duration is required for both ends.

**Denying a connection.** A common situation is a server TCP denying a connection, which can happen when the destination port number in the SYN segment defines a server that is not in the LISTEN state at the moment. The server TCP, after receiving the SYN segment, sends an RST + ACK segment that acknowledges the SYN and at the same time resets (denies) the connection, and it goes to the LISTEN state to wait for another connection. The client, after receiving the RST + ACK, goes to the CLOSED state.

**Aborting a connection.** A process can abort a connection instead of closing it, for example when it has failed or does not want the data in the queue to be sent, and TCP itself may abort a connection when it receives a segment belonging to a previous connection (incarnation). TCP then sends an RST + ACK segment and throws away all data in the queue, and the other TCP also throws away all queued data and informs its process with an error message. Both TCPs go to the CLOSED state immediately, and no ACK segment is generated in response to the RST segment. Because vendors implement this feature optionally, it does not appear in Figure 7.

---

<br>

## 7. Windows in TCP

### 7.1 Four Windows

TCP uses two windows, a send window and a receive window, for each direction of data transfer, so a bidirectional communication uses four windows. To keep the discussion simple, communication is assumed to be unidirectional (say, from client to server). Bidirectional communication can be viewed as two unidirectional communications with piggybacking.

A sliding window is used to make transmission more efficient and to control the flow of data so that the destination is not overwhelmed with data. TCP's sliding windows are byte oriented.

> **Definition:** The **receive window (rwnd)** is the number of bytes the receiver can accept before its buffer overflows and data is discarded; the receiver places it in the window size field of segments carrying an ACK to announce it to the other end.

> **Definition:** The **congestion window (cwnd)** is a value that the sender sets according to the state of the network to avoid congestion, limiting the amount of unacknowledged data (Chapter 9).

The window size at one end is determined by the lesser of the two values.

```math
\text{window size} = \min(\text{rwnd}, \text{cwnd})
```

To focus on flow control, this chapter assumes that cwnd is large enough that the window size is determined by rwnd. Congestion control is covered in Chapter 9.

### 7.2 The Send Window

```text
           Sf: first outstanding byte                             Timer
           |               Sn: next byte to send
           |               |
           v               v
 ... 200 [ 201  ...  260 | 261   ...                 300 ] 301 ...
 bytes that are   outstanding bytes      bytes that can be     bytes that cannot be
 acknowledged     (sent but not          sent (usable          sent until the right
 (can be purged   acknowledged)          window)               edge moves to the right
 from buffer)
         |<- send window size (advertised by receiver) ->|
```

*Figure 9. The TCP send window (window size 100 bytes)*

The send window in Figure 9 is 100 bytes in size (normally thousands of bytes). Bytes 201-260 have been sent but not acknowledged, bytes 261-300 can be sent now, and bytes from 301 on cannot be sent until the right edge of the window moves to the right. The size of the send window is dictated by the receiver (flow control) and by congestion in the network (congestion control). Kurose and Ross name these variables differently: `LastByteAcked` is the last byte acknowledged, so $`S_f`$ = `LastByteAcked` + 1, and `LastByteSent` is the last byte sent, so $`S_n`$ = `LastByteSent` + 1. The sender keeps the amount of unacknowledged data, `LastByteSent` - `LastByteAcked`, at or below rwnd.

The TCP send window is similar to the Selective Repeat send window of Chapter 7, with the following differences.

1. The window in SR numbers packets, but the window in TCP numbers bytes. Actual transmission takes place segment by segment, but the variables that control the window are expressed in bytes.
2. In some implementations TCP can store data received from the process and send them later. Here the sending TCP is assumed to be able to send data in segments as soon as it receives them from its process.
3. The theoretical SR protocol may use a timer for each packet sent, but the TCP protocol uses only one timer (Section 9).

### 7.3 The Receive Window

```text
           next byte to be pulled by the process
           |               Rn: next byte expected to receive
           |               |
           v               v
 ... 200 | 201  ...  260 [ 261   ...                 300 ] 301 ...
 bytes that have  bytes received      bytes that can be      bytes that cannot be
 already been     and acknowledged,   received from sender   received from sender
 pulled by the    waiting to be       (receive window size,
 process          consumed by process  rwnd)
         |<------------- allocated buffer -------------->|
```

*Figure 10. The TCP receive window and the allocated buffer (buffer size 100 bytes)*

In Figure 10 the allocated buffer is the 100 bytes 201-300. The 60 bytes 201-260 have been received and acknowledged but not yet pulled by the process, so the receive window is the 40 bytes 261-300. In the notation of Kurose and Ross, `LastByteRead` is the last byte the process has pulled from the buffer (byte 200 here).

The TCP receive window differs from the SR receive window in two ways.

1. TCP allows the receiving process to pull data at its own pace. Part of the allocated buffer may therefore be occupied by bytes that have been received and acknowledged but are waiting to be pulled by the receiving process. The receive window size is always smaller than or equal to the buffer size, and it determines the number of bytes the receiver can accept from the sender before being overwhelmed (flow control).

```math
\text{rwnd} = \text{buffer size} - \text{number of waiting bytes to be pulled}
```

2. TCP uses acknowledgments differently. An acknowledgment in SR is selective, defining the uncorrupted packets that have been received. The main acknowledgment mechanism in TCP is a cumulative acknowledgment announcing the next byte expected (in this respect TCP looks like GBN). Newer versions of TCP, however, use both cumulative and selective acknowledgments (Section 11.5).

The receive window closes (its left wall moves to the right) when more bytes arrive from the sender, and it opens (its right wall moves to the right) when more bytes are pulled by the process. In practice the receive window should never shrink (its right wall should never move to the left).

---

<br>

## 8. Flow Control

> **Definition:** **Flow control** is a speed-matching service that matches the rate at which the sender sends against the rate at which the receiving application reads, so that the sender does not overflow the receiver's receive buffer.

A TCP sender can also be throttled because of congestion within the IP network; this form of sender control is called congestion control (Chapter 9). Although flow control and congestion control take similar actions (throttling the sender), they do so for very different reasons, so the two terms must be distinguished. TCP also separates flow control from error control, and this section assumes that the logical channel between the sending and receiving TCPs is error free.

### 8.1 Data Flow and Flow-Control Feedback

```mermaid
graph LR
    subgraph SND["Sender"]
        SP["Application layer<br/>producer"] -->|"1. messages are pushed"| ST["Transport layer<br/>consumer and producer"]
        ST -.->|"5. flow control feedback"| SP
    end
    subgraph RCV["Receiver"]
        RT["Transport layer<br/>producer and consumer"] -->|"3. messages are pulled"| RP["Application layer<br/>consumer"]
    end
    ST -->|"2. segments are pushed"| RT
    RT -.->|"4. flow control feedback"| ST
```

*Figure 11. Data flow and flow-control feedback in TCP*

In Figure 11, data travel from the sending process down to the sending TCP, from the sending TCP to the receiving TCP, and from the receiving TCP up to the receiving process (paths 1, 2, and 3). Flow-control feedback travels from the receiving TCP to the sending TCP and from the sending TCP up to the sending process (paths 4 and 5). Most TCP implementations do not provide flow-control feedback from the receiving process to the receiving TCP; they let the receiving process pull data from the receiving TCP whenever it is ready. In other words, the receiving TCP controls the sending TCP, and the sending TCP controls the sending process. The feedback from the sending TCP to the sending process (path 5) is achieved by the sending TCP simply rejecting data when its window is full. The discussion of flow control therefore concentrates on the feedback from the receiving TCP to the sending TCP (path 4).

### 8.2 Opening, Closing, and Shrinking Windows

To achieve flow control, TCP makes the sender and the receiver adjust their window sizes. The size of the buffer at both parties is fixed when the connection is established, but the windows change. The opening, closing, and shrinking of the send window are controlled by the receiver, not the sender.

```text
                                Shrinking
                                <---------
          +-------------------------------------------+
 ... n-1  |  n  | n+1 |       ...        | m-1 |  m   | m+1 ...
          +-------------------------------------------+
          ----------->        Sliding Window            ----------->
          Closing                                       Opening

                    Window size = min(rwnd, cwnd)
```

*Figure 12. Opening, closing, and shrinking of the send window*

- **Closing.** The left wall of the window moves to the right. This happens when a new acknowledgment acknowledges some bytes so that the sender need not worry about them anymore.
- **Opening.** The right wall of the window moves to the right. This happens when the rwnd advertised by the receiver allows new bytes in the buffer to become eligible for sending.
- **Shrinking.** The right wall of the window moves to the left. This revokes the eligibility of some bytes for sending, which is a problem if the sender has already sent them (Section 8.4).

### 8.3 An Example of Flow Control

Figure 13 shows how the send and receive windows are set during the connection-establishment phase and how they change during data transfer, for unidirectional data transfer from the client to the server. Error control is ignored, and no segment is assumed to be corrupted, lost, duplicated, or to arrive out of order. Because the transfer is unidirectional, only one window at each side is shown.

```mermaid
sequenceDiagram
    participant C as Client (send window)
    participant S as Server (receive window)
    C->>S: 1. SYN, seqNo = 100
    Note over S: buffer of 800 allocated, rwnd = 800 (101-900)
    S->>C: 2. SYN + ACK, seqNo = 1000, ackNo = 101, rwnd = 800
    Note over C: send window set, size 800 (101-900)
    C->>S: 3. ACK, ackNo = 1001
    C->>S: 4. data, seqNo = 101, 200 bytes
    Note over C: 101-300 unacknowledged, 301-900 can be sent
    Note over S: 200 bytes received, window closes, rwnd = 600 (301-900)
    S->>C: 5. ACK, ackNo = 301, rwnd = 600
    Note over C: bytes acknowledged, window closes, size 600 (301-900)
    C->>S: 6. data, seqNo = 301, 300 bytes
    Note over C: 301-600 unacknowledged, 601-900 can be sent
    Note over S: 300 bytes received, 100 bytes consumed, rwnd = 400 (601-1000)
    S->>C: 7. ACK, ackNo = 601, rwnd = 400
    Note over C: window closes and opens, size 400 (601-1000)
    Note over S: 200 more bytes consumed, window opens, rwnd = 600 (601-1200)
    S->>C: 8. ACK, ackNo = 601, rwnd = 600
    Note over C: window opens, size 600 (601-1200)
```

*Figure 13. An example of flow control in unidirectional data transfer*

1. The client's SYN segment announces the initial seqNo = 100. When it arrives, the server allocates a buffer of 800 bytes (an assumption) and sets its window to cover the whole buffer (rwnd = 800).
2. The server's SYN + ACK segment carries ackNo = 101 and rwnd = 800, and the client sets a send window of 800 bytes starting at byte 101.
3. The client's ACK segment completes the handshake.
4. The client's process passes 200 bytes, which the client TCP sends as bytes 101 to 300. The server stores these bytes and closes its receive window from the left. The stored bytes occupy 200 bytes of the buffer, so rwnd is 600.
5. The server acknowledges the bytes up to 300 (ackNo = 301) and advertises rwnd = 600. The client purges the acknowledged bytes and closes its window to 600 bytes. Although the allocated buffer can hold 800 bytes, the window cannot open because the receiver does not allow it.
6. The client sends 300 more bytes with seqNo = 301. The server stores them, and its process pulls 100 bytes, so the window closes from the left by 300 bytes and opens from the right by 100 bytes, and the receive window becomes 400 bytes.
7. The server acknowledges the data (ackNo = 601) and advertises rwnd = 400. The client's send window likewise closes from the left by 300 bytes and opens from the right by 100 bytes.
8. After its process has pulled another 200 bytes, the server advertises rwnd = 600 with the same ackNo = 601, and the client opens its window by 200 bytes without closing it. Whether this segment is sent depends on the implementation; some implementations do not advertise the new rwnd until they receive more data.

### 8.4 Prohibiting the Shrinking of the Send Window

As stated above, the receive window cannot shrink. The send window, however, can shrink if the receiver defines an rwnd value that results in shrinking. Some implementations do not allow the send window to shrink, that is, they do not allow its right wall to move to the left. To prevent it, the receiver must keep the following relationship between the last and new acknowledgment numbers and the last and new rwnd values.

```math
\text{new ackNo} + \text{new rwnd} \geq \text{last ackNo} + \text{last rwnd}
```

The left side is the new position of the right wall in the sequence-number space, and the right side is the old position. The relationship states that the right wall must not move to the left, and it is a mandate for the receiver to check its advertisements. Note that the inequality is valid only if $`S_f < S_n`$ and that all calculations are modulo $`2^{32}`$.

For example, if the last advertisement was ackNo = 206 and rwnd = 12, the right wall is at 206 + 12 = 218. Suppose the sender has sent bytes 206 to 214, and bytes 206 to 209 have been acknowledged and purged. If the new advertisement is ackNo = 210 and rwnd = 4, then 210 + 4 = 214 < 218, so the send window shrinks. This creates a problem: byte 214, which has already been sent, falls outside the window. The receiver does not know which of bytes 210 to 217 have already been sent, so it must keep the relationship and leave the right wall where it was. One way to prevent this situation is for the receiver to postpone its feedback until its process has consumed enough bytes for the window to satisfy the relationship.

### 8.5 Window Shutdown and Probe Segments

Shrinking the send window by moving its right wall to the left is strongly discouraged, but there is one exception: the receiver can temporarily shut down the window by sending an rwnd of 0. This can happen if, for some reason, the receiver does not want to receive data from the sender for a while. In this case the sender does not actually shrink the window but stops sending data until a new advertisement arrives.

Even while the window is shut down, the sender can always send a segment with 1 byte of data, called a **probe**. The probe makes the receiver send an acknowledgment again, and once its buffer begins to empty, that acknowledgment carries a nonzero rwnd. Without probes, a receiver that has nothing to send would have no segment in which to announce the reopened window, and the sender would stay blocked. Probes are managed with the persistence timer (Section 10.6).

### 8.6 Silly Window Syndrome

> **Definition:** The **silly window syndrome** is the inefficiency in which, because the sending application creates data slowly or the receiving application consumes it slowly, TCP keeps sending segments that carry very little data relative to their headers.

For example, if TCP sends segments containing only 1 byte of data, a 41-byte datagram (including 20 bytes of TCP header and 20 bytes of IP header) transfers only 1 byte of user data. The overhead is 41/1, which means the capacity of the network is used very inefficiently. The inefficiency is even worse once the overhead of the data link and physical layers is considered.

**Syndrome created by the sender.** If the application writes 1 byte at a time and the sending TCP creates 1-byte segments, a great many 41-byte datagrams travel through the Internet. The sending TCP must therefore wait and collect data into a larger block, but if it waits too long, it delays the process. Nagle found a simple solution.

> **Definition:** **Nagle's algorithm** makes the sending TCP send the first piece of data immediately and thereafter accumulate data in the output buffer until either an acknowledgment arrives or enough data has accumulated to fill a maximum-size segment.

The elegance of Nagle's algorithm lies in its simplicity and in the fact that it takes into account both the speed of the application that creates the data and the speed of the network that transports it. If the application is faster than the network, the segments are larger (maximum-size segments); if the application is slower than the network, the segments are smaller (less than the maximum segment size).

**Syndrome created by the receiver.** Suppose the receiving application consumes data 1 byte at a time and the 4-kilobyte input buffer of the receiving TCP is full, so that the receiver has advertised a window size of zero. When the application reads 1 byte, the receiving TCP announces a window size of 1 byte, and the sending TCP sends a segment carrying only 1 byte of data. The procedure repeats for every byte consumed. Two solutions have been proposed to prevent it.

- **Clark's solution.** Send an acknowledgment as soon as the data arrive, but announce a window size of zero until either there is enough space to accommodate a segment of maximum size or at least half of the receive buffer is empty.
- **Delayed acknowledgment.** When a segment arrives, do not acknowledge it immediately.

> **Definition:** A **delayed acknowledgment** is the technique in which the receiver, on receiving a segment, does not acknowledge it immediately but postpones the acknowledgment until there is a decent amount of space in its input buffer or a period of time has passed.

A delayed acknowledgment prevents the sending TCP from sliding its window. After the sending TCP has sent the data in the window, it stops, and this kills the syndrome. Delayed acknowledgment also has another advantage: it reduces traffic, because the receiver does not have to acknowledge each segment. Its disadvantage is that the late acknowledgment may make the sender unnecessarily retransmit segments. TCP balances the advantages and disadvantages by specifying that an acknowledgment should not be delayed by more than 500 ms.

---

<br>

## 9. Error Control

TCP is a reliable transport-layer protocol. An application program that delivers a stream of data to TCP relies on TCP to deliver the entire stream to the application program at the other end in order, without error, and without any part lost or duplicated.

### 9.1 Types of Errors and Three Tools

IP service guarantees neither datagram delivery, nor in-order delivery, nor the integrity of the data. Datagrams can overflow router buffers and never reach their destination, arrive out of order, or have their bits corrupted, and segments suffer the same problems. The errors handled by TCP's error control are corrupted segments, lost segments, out-of-order segments, and duplicated segments.

Error control in TCP is achieved with three tools: checksum, acknowledgment, and time-out.

- **Checksum.** Each segment includes a checksum field used to check for a corrupted segment. A segment found corrupted by an invalid checksum is discarded by the destination TCP and considered lost. TCP uses a 16-bit checksum that is mandatory in every segment (Section 4.3).
- **Acknowledgment.** It confirms the receipt of uncorrupted data segments. Control segments that carry no data but consume a sequence number (SYN, FIN) are also acknowledged. ACK segments, however, are never acknowledged.
- **Time-out.** If a segment is not acknowledged before the time-out, it is considered corrupted or lost. The error-correction mechanism is retransmission driven by the time-out timer.

### 9.2 ACK Generation Rules

When does a receiver generate acknowledgments? Over the evolution of TCP, several rules have been defined and used by various implementations. Forouzan lists the six most common rules as follows; the order of a rule does not indicate its importance.

1. **Rule 1 (piggybacking).** When end A sends a data segment to end B, it must include (piggyback) an acknowledgment giving the next sequence number it expects to receive. This rule decreases the number of segments needed and therefore reduces traffic.
2. **Rule 2 (delayed ACK).** When the receiver has no data to send and receives an in-order segment (with the expected sequence number) whose preceding segment has already been acknowledged, it delays sending an ACK segment until another segment arrives or a period of time (normally 500 ms) has passed. In other words, the receiver must delay the ACK if there is only one outstanding in-order segment. This rule reduces ACK segment traffic.
3. **Rule 3 (immediate cumulative ACK).** When a segment with the expected sequence number arrives and the previous in-order segment has not been acknowledged, the receiver immediately sends an ACK segment. In other words, there should never be more than two in-order unacknowledged segments at any time. This prevents unnecessary retransmissions that may create congestion in the network.
4. **Rule 4 (immediate ACK on a gap).** When a segment arrives with an out-of-order sequence number higher than expected, the receiver immediately sends an ACK segment announcing the sequence number of the next expected segment. This leads to the fast retransmission of missing segments (Section 9.4).
5. **Rule 5 (segment filling the gap).** When a missing segment arrives, the receiver sends an ACK segment announcing the next sequence number expected. This informs the sender that the segments reported missing have been received.
6. **Rule 6 (duplicate segment).** If a duplicate segment arrives, the receiver discards it but immediately sends an acknowledgment indicating the next in-order segment expected. This solves some problems that arise when an ACK segment itself is lost (Section 9.5).

### 9.3 Retransmission and Out-of-Order Segments

The heart of the error-control mechanism is the retransmission of segments. When a segment is sent, it is stored in a queue until it is acknowledged. When the retransmission timer expires or the sender receives three duplicate ACKs for the first segment in the queue, that segment is retransmitted. No retransmission timer is set for an ACK segment that carries only an acknowledgment.

- **Retransmission after RTO.** The sending TCP maintains one **retransmission timeout (RTO)** for each connection. When the timer expires, TCP sends the segment at the front of the queue (the segment with the smallest sequence number) and restarts the timer. The value of the RTO is dynamic and is updated based on the round-trip time (RTT) of segments (Section 10). Forouzan calls a TCP that uses only this mechanism Tahoe.
- **Retransmission after three duplicate ACKs.** The previous rule suffices if the RTO value is not large. To improve throughput, however, most implementations today follow the three-duplicate-ACKs rule and retransmit the missing segment immediately instead of waiting for a time-out (fast retransmit, Section 9.4). Forouzan calls a TCP that uses this feature Reno. If three duplicate acknowledgments (that is, an original ACK plus three exactly identical copies) arrive, the next segment is retransmitted without waiting for the time-out. The names Tahoe and Reno reappear in Chapter 9 to describe differences in congestion-control behavior.

**Out-of-order segments.** TCP implementations today do not discard out-of-order segments. They store them temporarily and flag them as out of order until the missing segments arrive. Out-of-order segments, however, are never delivered to the process.

### 9.4 Fast Retransmit

One problem with timeout-triggered retransmissions is that the timeout period can be relatively long. When a segment is lost, the long timeout forces the sender to delay resending the lost packet, increasing the end-to-end delay. Fortunately, the sender can often detect packet loss well before the timeout by noticing so-called duplicate ACKs (Chapter 7).

When a TCP receiver receives a segment with a sequence number larger than the next expected in-order sequence number, it detects a gap in the data stream, that is, a missing segment. This gap could be the result of lost or reordered segments within the network. Since TCP does not use negative acknowledgments, the receiver cannot send an explicit NAK; instead, it reacknowledges the last in-order byte of data it has received (generates a duplicate ACK, Rule 4). Because a sender often sends many segments back to back, if one segment is lost there will likely be many back-to-back duplicate ACKs.

> **Definition:** **Fast retransmit** is the technique in which a TCP sender, on receiving three duplicate ACKs for the same data, takes this as an indication that the segment following the segment acknowledged three times has been lost and resends it immediately, before that segment's timer expires.

```mermaid
sequenceDiagram
    participant A as Host A
    participant B as Host B
    Note over A: start timer
    A->>B: seq = 92, 8 bytes of data
    A-xB: seq = 100, 20 bytes of data (lost)
    A->>B: seq = 120, 15 bytes of data
    A->>B: seq = 135, 6 bytes of data
    A->>B: seq = 141, 16 bytes of data
    B->>A: ack = 100
    B->>A: ack = 100 (duplicate 1)
    B->>A: ack = 100 (duplicate 2)
    B->>A: ack = 100 (duplicate 3)
    Note over A: three duplicate ACKs, fast retransmit before the timeout
    A->>B: seq = 100, 20 bytes of data
```

*Figure 14. Fast retransmit: retransmitting the missing segment before the segment's timer expires*

In Figure 14 the second segment is lost and is retransmitted before its timer expires. The first ack = 100 is the original acknowledgment for the seq 92 segment, and the next three are duplicate ACKs generated each time the seq 120, 135, and 141 segments arrive out of order.

The sender waits for three duplicate ACKs rather than one because duplicate ACKs arise not only from segment loss but also from segments being reordered within the network. With reordering, in which a few segments arrive slightly late, one or two duplicate ACKs appear and then the missing segment arrives and fills the gap. Waiting for three duplicate ACKs reduces the chance of mistaking simple reordering for loss and retransmitting unnecessarily, while still responding to loss much sooner than a timeout.

### 9.5 Error-Control Scenarios Viewed Through the ACK Rules

Forouzan shows with several scenarios how the ACK generation rules of Section 9.2 are applied in practice. In the figures below, a segment carrying data is shown with its range of byte numbers and the value of its acknowledgment field, and a segment carrying only an acknowledgment is shown with its acknowledgment number.

**Normal operation.** The first scenario is bidirectional data transfer between two systems. The client TCP sends one segment, and the server TCP sends three.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Seq 1201-1400, Ack 4001 (Rule 1)
    S->>C: Seq 4001-5000, Ack 1401 (Rule 1)
    Note over C: start ACK-delaying timer
    Note over C: 500 ms time-out
    C->>S: Ack 5001 (Rule 2)
    S->>C: Seq 5001-6000, Ack 1401 (Rule 1)
    Note over C: start ACK-delaying timer
    S->>C: Seq 6001-7000, Ack 1401 (Rule 1)
    Note over C: arrives before 500 ms, stop timer
    C->>S: Ack 7001 (Rule 3)
```

*Figure 15. Normal operation of bidirectional data transfer and the ACK rules*

Rule 1 applies to the client's first segment and to all three server segments: there are data to send, so the segment also announces the next byte expected. When the client receives the server's first segment, it has no more data to send and needs to send only an ACK segment, but according to Rule 2 it delays the acknowledgment for 500 ms to see whether more segments arrive. When the ACK-delaying timer matures, it sends the acknowledgment. The client cannot delay the acknowledgment forever, because it does not know whether other segments are coming. When the next segment arrives, another ACK-delaying timer is set, but the third segment arrives before it matures, so according to Rule 3 an acknowledgment is sent immediately. The RTO timer is not shown because no segment is lost or delayed.

**Lost segment.** A lost segment and a corrupted segment are treated the same way by the receiver: a lost segment is discarded somewhere in the network, and a corrupted segment is discarded by the receiver itself, and both are considered lost. Data transfer is assumed to be unidirectional: one side only sends and the other only receives.

```mermaid
sequenceDiagram
    participant C as Client (RTO)
    participant S as Server (receiver buffer)
    Note over C: start RTO
    C->>S: Seq 501-600
    C->>S: Seq 601-700
    S->>C: Ack 701 (Rule 3)
    Note over C: stop RTO, start again
    C-xS: Seq 701-800 (lost)
    C->>S: Seq 801-900
    Note over S: out of order, stored with a gap
    S->>C: Ack 701 (Rule 4)
    Note over C: time-out, restart
    C->>S: Seq 701-800 (resent)
    Note over S: gap filled
    S->>C: Ack 901 (Rule 5)
    Note over C: stop RTO
```

*Figure 16. Retransmission of a lost segment and the ACK rules*

The sender sends segments 1 and 2, which are acknowledged immediately by an ACK (Rule 3). Segment 3, however, is lost. The receiver receives segment 4, which is out of order, stores its data in its buffer while leaving a gap to indicate that there is no continuity in the data, and immediately sends an acknowledgment showing the next byte it expects (Rule 4). The receiver stores bytes 801 to 900 but never delivers them to the application until the gap is filled.

The sending TCP keeps one RTO timer for the whole period of the connection. When the timer for the third segment expires, the sending TCP resends segment 3, which arrives this time and is acknowledged properly (Rule 5).

**Fast retransmission.** If the RTO is larger and the sender keeps sending segments, three duplicate ACKs (Rule 4) arrive before the time-out, and the missing segment is resent immediately (Section 9.4).

**Delayed segment and duplicate segment.** Each IP datagram may take a different route with a different delay, so a segment may arrive after it has already been resent because of a time-out. Such a segment is a duplicate segment, which the receiver discards and answers with an ACK announcing the next byte expected (Rule 6).

**Lost acknowledgment corrected automatically.** Because acknowledgments are cumulative, the information in a lost acknowledgment is contained in the next one, and the sender may not even notice the loss.

**Lost acknowledgment corrected by resending a segment.** If the next acknowledgment is delayed for a long time or there is no next acknowledgment (the lost acknowledgment was the last one sent), the RTO timer triggers the correction. A duplicate segment results. When the receiver receives the duplicate segment, it discards it and immediately resends the last ACK (Rule 6) to tell the sender that the segments have been received.

```mermaid
sequenceDiagram
    participant C as Client (RTO)
    participant S as Server
    Note over C: start RTO
    C->>S: Seq 501-600
    C->>S: Seq 601-700
    S-xC: Ack 701 (lost)
    Note over C: time-out, restart
    C->>S: Seq 501-600 (resent)
    Note over S: duplicate segment, discarded
    S->>C: Ack 701 (Rule 6)
    Note over C: stop RTO
```

*Figure 17. A lost acknowledgment corrected by resending a segment*

Note that only one segment is retransmitted although two segments are unacknowledged. When the sender receives the resent ACK, it knows that both segments arrived safe and sound, because the acknowledgment is cumulative.

**Deadlock created by a lost acknowledgment.** If the ACK that reopens a window shut down with rwnd = 0 is lost, the sender waits for that acknowledgment while the receiver waits for data, and neither proceeds. This deadlock is prevented by the persistence timer (Section 10.6).

### 9.6 Simplified FSMs of the Sender and Receiver

Forouzan models data transfer in the ESTABLISHED state with simplified FSMs that resemble those of the SR protocol of Chapter 7, assuming unidirectional communication and ignoring selective acknowledgment and congestion control. The sender is in the Ready state while its window has room and in the Blocking state while the window is full, and its events are those of Section 9.3: data from the application (send a segment, and start the timer if it is the first in the queue), a time-out (resend the first segment in the queue), a new ACK (slide the window and adjust its size according to rwnd), and the third duplicate ACK (fast retransmission). The receiver's events follow the ACK generation rules of Section 9.2. These FSMs differ from the SR FSMs in the sender's fast retransmission, the adjustment of the window size according to rwnd, and the receiver's delayed and duplicate ACKs.

### 9.7 TCP Compared with GBN and SR

TCP acknowledgments are cumulative, and the sender tracks only the oldest unacknowledged byte and the next byte to send, so TCP looks like a GBN-style protocol. Unlike GBN, however, TCP buffers correctly received out-of-order segments and retransmits only the one segment whose timer expires. If the acknowledgment for segment n is lost but the acknowledgment for segment n + 1 arrives before the time-out, TCP retransmits nothing, whereas GBN would resend segment n and all the segments after it. With selective acknowledgment (Section 11.5) the sender also skips the retransmission of segments that the receiver has already acknowledged selectively, which makes TCP much like SR. Kurose and Ross therefore classify the error recovery of TCP as a hybrid of the GBN and SR protocols, and Forouzan regards it as closest to SR.

---

<br>

## 10. RTT Estimation and Timers

Like the rdt protocols of Chapter 7, TCP uses a timeout and retransmission mechanism to recover from lost segments. The concept is simple, but many subtle issues arise when it is implemented in an actual protocol. The most obvious is the length of the timeout interval. The timeout should be larger than the connection's round-trip time (RTT), the time from when a segment is sent until it is acknowledged; otherwise unnecessary retransmissions would be sent. But how much larger? How should the RTT be estimated? Should there be a timer for every unacknowledged segment?

> **Definition:** The **retransmission timeout (RTO)** is the time a sender waits for an acknowledgment after sending a segment; when it expires, the segment is retransmitted. TCP computes this value dynamically from measurements of the RTT.

### 10.1 RTT Samples

The sample RTT of a segment (`SampleRTT`) is the time between when the segment is sent (passed to IP) and when an acknowledgment for it is received. Forouzan calls it the measured RTT ($`RTT_M`$). Segments and acknowledgments do not correspond one to one, and several segments may be acknowledged together. The measured RTT of a segment is the time for the segment to reach the destination and be acknowledged, even if the acknowledgment covers other segments as well.

- Most TCP implementations do not measure a `SampleRTT` for every transmitted segment but take only one measurement at a time. That is, at any point in time the `SampleRTT` is being estimated for only one of the transmitted but unacknowledged segments, so a new `SampleRTT` is obtained approximately once every RTT.
- TCP never computes a `SampleRTT` for a segment that has been retransmitted; it measures only segments transmitted once (Karn's algorithm, Section 10.5).

### 10.2 Estimated RTT

`SampleRTT` values fluctuate from segment to segment because of congestion in routers and varying load on end systems, so any single value may be atypical. To estimate a typical RTT, it is natural to average the `SampleRTT` values. Each time TCP obtains a new `SampleRTT`, it updates the average, `EstimatedRTT` (Forouzan's smoothed RTT, $`RTT_S`$), with the following formula.

```math
\text{EstimatedRTT} = (1 - \alpha) \cdot \text{EstimatedRTT} + \alpha \cdot \text{SampleRTT}
```

The formula is written in the form of a programming-language assignment: the new `EstimatedRTT` is a weighted combination of the previous `EstimatedRTT` and the new `SampleRTT`. The recommended value of $`\alpha`$ is 0.125 (1/8), in which case the formula becomes the following.

```math
\text{EstimatedRTT} = 0.875 \cdot \text{EstimatedRTT} + 0.125 \cdot \text{SampleRTT}
```

`EstimatedRTT` is a weighted average of the `SampleRTT` values that puts more weight on recent samples than on old ones. This is natural, since recent samples better reflect the current congestion in the network. In statistics such an average is called an **exponential weighted moving average (EWMA)**. Unrolling the formula, the sample from $`k`$ steps ago carries weight $`0.125 \times 0.875^k`$, so the weights decay exponentially fast from the most recent sample: 0.125, 0.109, 0.096, 0.084, and so on. After the first measurement, `EstimatedRTT` = `SampleRTT` (Forouzan).

### 10.3 RTT Deviation and the Retransmission Timeout

In addition to an estimate of the RTT, it is valuable to have a measure of its variability. The RTT deviation `DevRTT` (Forouzan's $`RTT_D`$) estimates how much `SampleRTT` typically deviates from `EstimatedRTT`.

```math
\text{DevRTT} = (1 - \beta) \cdot \text{DevRTT} + \beta \cdot \lvert \text{SampleRTT} - \text{EstimatedRTT} \rvert
```

`DevRTT` is an EWMA of the difference between `SampleRTT` and `EstimatedRTT`. If the `SampleRTT` values fluctuate little, `DevRTT` is small; if they fluctuate a lot, `DevRTT` is large. The recommended value of $`\beta`$ is 0.25. According to Forouzan, after the first measurement `DevRTT` = `SampleRTT` / 2.

The timeout interval should be greater than or equal to `EstimatedRTT`, or unnecessary retransmissions would be sent. But it should not be much larger than `EstimatedRTT`, or TCP would not quickly retransmit a lost segment, leading to large data-transfer delays. It is therefore desirable to set the timeout to `EstimatedRTT` plus some margin that is large when the `SampleRTT` values fluctuate a lot and small when they fluctuate little. Taking all of this into account, TCP sets the retransmission timeout interval as follows.

```math
\text{TimeoutInterval} = \text{EstimatedRTT} + 4 \cdot \text{DevRTT}
```

An initial `TimeoutInterval` value of 1 second is recommended (Kurose and Ross). When a timeout occurs, the `TimeoutInterval` is doubled to avoid a premature timeout for a subsequent segment that will soon be acknowledged (Section 10.5). As soon as a segment is received and `EstimatedRTT` is updated, however, the `TimeoutInterval` is again computed with the formula above.

| Meaning | Kurose and Ross | Forouzan |
|:-----|:-----|:-----|
| Measured RTT | `SampleRTT` | $`RTT_M`$ |
| Smoothed RTT | `EstimatedRTT` | $`RTT_S`$ |
| RTT deviation | `DevRTT` | $`RTT_D`$ |
| Retransmission timeout | `TimeoutInterval` | RTO |

*Table 5. Correspondence between the RTT estimation variables of the two textbooks*

> **Note:** The value of `DevRTT` differs slightly depending on the order in which `EstimatedRTT` and `DevRTT` are updated. The calculations in these notes, like Forouzan's examples, update `EstimatedRTT` first and use the new value in the `DevRTT` formula.

### 10.4 A Computation Example

Forouzan's example shows how the variables change during connection establishment and part of the data transfer.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over S: no RTT values, RTO = 6.00
    S->>R: SYN, Seq 1400
    R->>S: SYN + ACK, Seq 4000, Ack 1401
    Note over S: RTTM = 1.5, RTTS = 1.50, RTTD = 0.75, RTO = 4.50
    S->>R: ACK, Seq 1401, Ack 4001
    Note over S: a new RTT measurement starts
    S->>R: data 1401-1500, Ack 4001
    S->>R: data 1501-1600, Ack 4001
    R->>S: ACK, Seq 4001, Ack 1601
    Note over S: RTTM = 2.50, RTTS = 1.625, RTTD = 0.78, RTO = 4.75
```

*Figure 18. RTT estimation during connection establishment and data transfer (in seconds)*

1. When the SYN segment is sent, $`RTT_M`$, $`RTT_S`$, and $`RTT_D`$ have no values, and the RTO is set to 6.00 seconds.
2. When the SYN + ACK segment arrives, $`RTT_M`$ is measured as 1.5 seconds. Since this is the first measurement, the values are as follows.

```math
RTT_S = 1.5, \quad RTT_D = \frac{1.5}{2} = 0.75, \quad RTO = 1.5 + 4 \times 0.75 = 4.5
```

3. A new RTT measurement starts when the first data segment is sent. No measurement starts when the ACK segment is sent, because it does not consume a sequence number and there is no time-out. No measurement starts for the second data segment either, because a measurement is already in progress. The last ACK segment acknowledges both data segments (cumulatively), but its arrival finalizes $`RTT_M`$ for the first segment. With $`RTT_M`$ = 2.5 seconds, the values are as follows.

```math
\begin{aligned}
RTT_S &= \tfrac{7}{8} \times 1.5 + \tfrac{1}{8} \times 2.5 = 1.625 \\
RTT_D &= \tfrac{3}{4} \times 0.75 + \tfrac{1}{4} \times \lvert 1.625 - 2.5 \rvert = 0.5625 + 0.21875 = 0.78125 \\
RTO &= 1.625 + 4 \times 0.78125 = 4.75
\end{aligned}
```

> **Note:** The textbook by Forouzan rounds $`RTT_D`$ to 0.78, so its RTO is 1.625 + 4 × 0.78 = 4.745, which it prints as 4.74 seconds. With the unrounded $`RTT_D`$ = 0.78125 the RTO is exactly 4.75 seconds; the difference comes only from rounding. Figure 19 in Section 10.5 keeps the textbook's values 4.74 and 2 × 4.74 = 9.48 seconds, which are 4.75 and 2 × 4.75 = 9.50 seconds without rounding.

### 10.5 Karn's Algorithm and Exponential Backoff

Suppose a segment is not acknowledged within the retransmission timeout and is retransmitted. When the sending TCP receives an acknowledgment for this segment, it cannot tell whether the acknowledgment is for the original segment or for the retransmitted one. If the original segment was lost and the acknowledgment is for the retransmission, the RTT should be computed from the time of the retransmission, so there is an ambiguity. Karn solved this ambiguity.

> **Definition:** **Karn's algorithm** is the rule that the round-trip time of a retransmitted segment is not used in RTT estimation, and that $`RTT_S`$ is not updated until a segment is sent and acknowledged without retransmission.

What happens to the RTO when a retransmission occurs? Most TCP implementations use an **exponential backoff** strategy, doubling the RTO for each retransmission: twice the RTO after one retransmission, four times after two, and so on. A timer expiration is most likely caused by congestion in the network, so retransmitting at longer and longer intervals also acts as a limited form of congestion control that keeps the congestion from getting worse (Chapter 9).

Continuing the example of Section 10.4 gives the following.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over S: previous values RTTM = 2.50, RTTS = 1.625, RTTD = 0.78, RTO = 4.74
    Note over S: start timer
    S-xR: data 1601-1700, Seq 1601, Ack 4001 (lost)
    Note over S: time-out, RTO = 2 × 4.74 = 9.48 (exponential backoff)
    S->>R: data 1601-1700 (resent)
    R->>S: ACK, Seq 4001, Ack 1701
    Note over S: stop timer, RTO stays 9.48 (Karn's algorithm)
    Note over S: start timer
    S->>R: data 1701-1800, Seq 1701, Ack 4001
    R->>S: ACK, Seq 4001, Ack 1801
    Note over S: RTTM = 4.00, RTTS = 1.92, RTTD = 1.105, RTO = 6.34
```

*Figure 19. Exponential backoff and Karn's algorithm (in seconds, with the textbook's rounded values)*

The first segment is sent but lost. When the RTO timer expires after 4.74 seconds, the segment is retransmitted and the timer is set to 9.48 seconds, twice the previous RTO. This time the ACK arrives before the time-out. But this ACK may be for the retransmitted segment, so it is not used in the RTT calculation (Karn's algorithm), and the RTO is not recalculated until a new segment is sent and its ACK received without retransmission. If the $`RTT_M`$ of the next segment is 4.00 seconds, the new values are as follows (using, as the textbook does, the previous values $`RTT_S`$ = 1.625 and $`RTT_D`$ = 0.78).

```math
\begin{aligned}
RTT_S &= \tfrac{7}{8} \times 1.625 + \tfrac{1}{8} \times 4.00 \approx 1.92 \\
RTT_D &= \tfrac{3}{4} \times 0.78 + \tfrac{1}{4} \times \lvert 1.92 - 4.00 \rvert = 0.585 + 0.52 = 1.105 \\
RTO &= 1.92 + 4 \times 1.105 = 6.34
\end{aligned}
```

Computing with the unrounded value ($`RTT_D`$ = 0.78125 from Section 10.4) gives the same RTO of about 6.34 seconds.

### 10.6 Persistence, Keepalive, and TIME-WAIT Timers

To perform its operation smoothly, most TCP implementations use at least four timers: the retransmission, persistence, keepalive, and TIME-WAIT timers. The single retransmission timer of a connection works as described in Section 9.3: it runs while the sending queue is not empty, and it is restarted whenever the first segment in the queue is resent or segments are acknowledged while others remain unacknowledged.

**Persistence timer.** An ACK segment is neither acknowledged nor retransmitted, so if the ACK that announces a nonzero window size after a zero-window advertisement is lost, the deadlock of Section 9.5 arises. To prevent it, the sending TCP starts a persistence timer when it receives an acknowledgment with a window size of zero, and when the timer goes off, it sends a probe (Section 8.5). The probe carries 1 byte of new data; its sequence number is never acknowledged and is ignored in calculating the sequence numbers for the rest of the data. The probe causes the receiving TCP to resend the acknowledgment. The value of the persistence timer is set to the value of the retransmission time. If no response is received, the sender sends another probe and doubles the value of the persistence timer, and after the value reaches a threshold (usually 60 seconds), it sends one probe every 60 seconds until the window is reopened.

**Keepalive timer.** Some implementations use a keepalive timer to prevent a long idle connection between two TCPs. Suppose a client opens a TCP connection to a server, transfers some data, and becomes silent. Perhaps the client has crashed, in which case the connection remains open forever. To remedy this, most implementations equip the server with a keepalive timer. Each time the server hears from the client, it resets this timer. The time-out is usually 2 hours. If the server does not hear from the client for 2 hours, it sends a probe segment, and if there is no response after 10 probes sent 75 seconds apart, it assumes that the client is down and terminates the connection.

**TIME-WAIT timer.** This is the 2MSL timer used during connection termination; the reasons for it were covered in Section 6.4.

---

<br>

## 11. Options

The TCP header can have up to 40 bytes of optional information. Options convey additional information to the destination or align other options.

### 11.1 Classification of Options

Options fall into two categories: 1-byte options and multiple-byte options. The first category contains end of option list and no operation, and the second contains, in most implementations, five options: maximum segment size, window scale factor, timestamp, SACK-permitted, and SACK. Each option is identified by a kind field, and multiple-byte options have a length field.

| Category | Option | Kind | Length (bytes) | Purpose |
|:-----|:-----|:-----|:-----|:-----|
| 1-byte | End of option list (EOP) | 0 | 1 | Padding at the end of the option section |
| 1-byte | No operation (NOP) | 1 | 1 | Filler for aligning other options |
| Multiple-byte | Maximum segment size (MSS) | 2 | 4 | Maximum size of data that can be received |
| Multiple-byte | Window scale factor | 3 | 3 | Increases the window size by a power of 2 |
| Multiple-byte | SACK-permitted | 4 | 2 | Announces SACK support during connection establishment |
| Multiple-byte | SACK | 5 | Variable | Reports out-of-order or duplicated blocks |
| Multiple-byte | Timestamp | 8 | 10 | RTT measurement and PAWS |

*Table 6. Kinds and lengths of TCP options*

### 11.2 The Maximum-Segment-Size Option

The maximum-segment-size option carries the MSS of Section 1.2: each party announces the size of the largest unit of data it can receive, in a 16-bit field (0-65,535 bytes). The option is sent during connection establishment, and if a party does not send it, the default value is 536 bytes.

> **Key Point:** The value of the MSS is determined during connection establishment and does not change during the connection.

### 11.3 The Window-Scale-Factor Option

The window size field in the header defines the size of the sliding window. The field is 16 bits long, so the window can range from 0 to 65,535 bytes. Although this seems large, it may not be sufficient, especially when data travel through a long fat pipe, a long channel with a wide bandwidth. To increase the window size, a window scale factor is used. The new window size is found by raising 2 to the window scale factor and multiplying the result by the window size in the header.

```math
\text{new window size} = \text{window size defined in the header} \times 2^{\text{window scale factor}}
```

The scale factor is sometimes called the shift count, because multiplying by a power of 2 is the same as a left shift in a bitwise operation. For example, if the window scale factor is 3 and an end point receives an acknowledgment advertising a window size of 32,768, the window size this end can use is 32,768 × $`2^3`$ = 262,144 bytes. The same value is obtained by shifting 32,768 three bits to the left.

Although the scale factor could be as large as 255, the largest value allowed by TCP/IP is 14, so the maximum window size is $`2^{16} \times 2^{14} = 2^{30}`$, which is less than the maximum value of the sequence number. Note that the window size cannot be greater than the maximum value of the sequence number. The window scale factor can also be determined only during the connection-establishment phase. During data transfer the window size in the header may change, but it must always be multiplied by the same scale factor. If one end point sets the window scale factor to 0, it supports the option but does not want to use it for this connection.

### 11.4 The Timestamp Option

The timestamp option is a 10-byte option with a timestamp value field and a timestamp echo reply field. The end with the active open announces a timestamp in the connection request segment (SYN), and if it receives a timestamp in the next segment (SYN + ACK) from the other end, it may use timestamps; otherwise it does not use them any more. The timestamp option has two applications: measuring the RTT and protection against wrapped sequence numbers (PAWS).

**Measuring RTT.** When TCP is ready to send a segment, it reads the system clock and inserts the value, a 32-bit number, in the timestamp value field. The receiver, when sending an acknowledgment for this segment or a cumulative acknowledgment covering its bytes, copies the received timestamp into the timestamp echo reply field. The sender, on receiving the acknowledgment, subtracts the echo reply value from the current time shown by its clock to find the RTT. Since all calculations are based on the sender's clock, the sender's and receiver's clocks need not be synchronized, and since the time the segment left is carried in the segment, the sender need not remember or store it.

**PAWS (protection against wrapped sequence numbers).** The 32-bit sequence number can wrap around in a high-speed connection: a sequence number n can occur again during the lifetime of the same connection, and a duplicate of an old segment could then be taken as belonging to the new round. The solution is to identify a segment by the combination of its timestamp and sequence number. For example, the two segments 400:12,001 and 700:12,001 belong to different rounds, since the first was sent at time 400 and the second at time 700.

### 11.5 The SACK-Permitted and SACK Options

The acknowledgment field of the TCP segment is cumulative: it reports only the last consecutive byte received and is silent about bytes that arrived out of order and about duplicate segments. Selective acknowledgment (SACK) was proposed to improve performance. It tells the sender which segments arrived out of order, so that only the missing ones are resent, and it can also list duplicate segments, which helps the sender find segments retransmitted because of a short time-out.

- **SACK-permitted option.** A 2-byte option used only during connection establishment. The host that sends the SYN segment adds this option to show that it supports the SACK option, and if the other end also includes this option in its SYN + ACK segment, the two ends can use the SACK option during data transfer. This option is not allowed during the data-transfer phase.
- **SACK option.** A variable-length option used during data transfer only if both ends exchanged SACK-permitted options during connection establishment. The option includes a list of blocks that arrived out of order, each occupying two 32-bit numbers that define the beginning and the end of the block. Because the space allowed for options in TCP is only 40 bytes, a SACK option cannot define more than 4 blocks: the information for 5 blocks occupies (5 × 2) × 4 + 2 = 42 bytes, beyond the size of the option section (4 blocks occupy 34 bytes). If the SACK option is used with other options, the number of blocks may be reduced further. If the implementation allows it, the first block of the SACK option can be used to report duplicates.

**Example of a list of out-of-order blocks.** Suppose an end has received five segments: 0001:1000, 1001:2000, 4001:5000, 5001:6000, and 8001:9000. The first and second segments are consecutive, so a cumulative acknowledgment can report their reception. Segments 3, 4, and 5, however, are out of order, with a gap between the second and third and a gap between the fourth and fifth. An ACK together with a SACK makes the situation clear to the sender. The ACK value is 2001, so the sender need not worry about bytes 1 to 2000. The SACK has two blocks: the first announces that bytes 4001 to 6000 arrived out of order, and the second that bytes 8001 to 9000 did. This means that bytes 2001 to 4000 and 6001 to 8000 were lost or discarded, and the sender can resend only these bytes.

**Reporting duplicate segments.** Only the first block of a SACK option can report duplicate data, and the other blocks report out-of-order data. The sender recognizes the duplicate because the bytes of the first block are already acknowledged by the ACK field. For example, if 0001:1000, 4001:5000, 5001:6000, and 0001:1000 have been received, the ACK is 1001, the first SACK block, 1-1000, is a duplicate, and the second block, 4001-6000, is out-of-order data.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| The TCP header has a segment number field. | **F.** The TCP header has no segment number; it has a sequence number and an acknowledgment number that refer to bytes. |
| An ACK segment carrying no data also consumes one sequence number. | **F.** An ACK segment carrying no data consumes no sequence number. The control segments that consume a sequence number are SYN, SYN + ACK, FIN, and FIN + ACK. |
| The MSS is the maximum size of a segment including the TCP header and data. | **F.** The MSS is the maximum size of the application data a segment can carry and does not include headers. |
| The receive window shrinks by the number of bytes received but not yet read by the application. | **T.** rwnd = buffer size - number of bytes waiting to be pulled by the process. |
| A TCP sender performs fast retransmit as soon as it receives the same ACK twice. | **F.** It performs fast retransmit after receiving an original ACK and three duplicate ACKs, four identical ACKs in all. One or two duplicate ACKs may be caused by simple reordering. |
| The round-trip time of a retransmitted segment is also used in RTT estimation. | **F.** Under Karn's algorithm the RTT of a retransmitted segment is not used. |
| The TIME-WAIT state is needed to respond when the last ACK is lost and the other side resends its FIN. | **T.** It also keeps duplicate segments of a previous connection from mixing into a new connection with the same socket addresses. |
| Nagle's algorithm is a solution to the silly window syndrome created by the receiver. | **F.** Nagle's algorithm is the sender-side solution; the receiver-side solutions are Clark's solution and delayed acknowledgment. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| TCP connection | A TCP connection is a logical connection whose state resides only in the two end systems; it is full duplex and point to point. |
| MSS | The MSS is the maximum application data in a segment, typically 1,460 bytes with a 1,500-byte MTU, with a default of 536 bytes. |
| Byte stream | TCP treats data as a byte stream without message boundaries and sends it in segments through sending and receiving buffers. |
| Numbering system | Every byte is numbered; the sequence number is the number of the segment's first byte, and the acknowledgment number is the number of the next byte expected and is cumulative. |
| Segment header | The header is 20-60 bytes and consists of ports, sequence number, acknowledgment number, header length, flags, window, mandatory checksum, urgent pointer, and options. |
| Three-way handshake | SYN, SYN + ACK, and ACK synchronize both ISNs; SYN and SYN + ACK each consume one sequence number, and an ACK without data consumes none. |
| SYN flooding | A denial-of-service attack that exhausts server resources with half-open connections; SYN cookies prevent it by verifying the ACK with a hash without storing state. |
| Connection termination | There are three-way termination with FIN, FIN + ACK, and ACK and four-way termination including the half-close, and the side that closes first waits 2MSL in TIME-WAIT. |
| State transition diagram | TCP has 11 states: CLOSED, LISTEN, SYN-SENT, SYN-RCVD, ESTABLISHED, FIN-WAIT-1, FIN-WAIT-2, CLOSING, TIME-WAIT, CLOSE-WAIT, and LAST-ACK. |
| Flow control | The rwnd = buffer size - number of waiting bytes advertised by the receiver sets the size of the send window, and the window opens and closes but must not shrink. |
| Silly window syndrome | The inefficiency of exchanging very small segments; the sender prevents it with Nagle's algorithm, and the receiver with Clark's solution or delayed acknowledgment. |
| ACK generation rules | Six rules: piggybacking, delayed ACK (up to 500 ms), an immediate ACK for every two segments, an immediate duplicate ACK on a gap, an immediate ACK when a gap is filled, and an immediate ACK for a duplicate segment. |
| Retransmission | One timer manages the oldest unacknowledged segment, which is resent when the RTO expires or three duplicate ACKs arrive. |
| RTT estimation | EstimatedRTT and DevRTT are EWMAs with α = 0.125 and β = 0.25, TimeoutInterval = EstimatedRTT + 4 × DevRTT, and Karn's algorithm and exponential backoff are used. |
| Timers | Four timers are used: retransmission, persistence (preventing zero-window deadlock), keepalive (cleaning up idle connections), and TIME-WAIT (2MSL). |
| Options | EOP, NOP, MSS, window scale factor, timestamp (RTT measurement and PAWS), SACK-permitted, and SACK, with at most 40 bytes of options. |

---

<br>

## Self-Check Questions

1. **Sequence numbers:** On a TCP connection whose initial sequence number is 20,000, a 6,000-byte file is sent after the handshake in six segments of 1,000 bytes. Find the sequence number and byte range of each segment, and the acknowledgment number the receiver sends after receiving the whole file.

   <details>
   <summary>Answer</summary>

   The SYN segment consumes sequence number 20,000, so the first data byte is numbered 20,001. The sequence numbers of the segments are 20,001, 21,001, 22,001, 23,001, 24,001, and 25,001, and their byte ranges are 20,001-21,000, 21,001-22,000, 22,001-23,000, 23,001-24,000, 24,001-25,000, and 25,001-26,000. The last byte is 26,000, so the receiver's acknowledgment number is 26,001.

   </details>

2. **Handshake and acknowledgment numbers:** The client's ISN is 5,000 and the server's ISN is 9,000. After the three-way handshake, the client sends one segment with 200 bytes of data and the server acknowledges it. Find (a) the ack value of the SYN + ACK segment, (b) the seq and ack values of the third handshake segment (ACK), (c) the seq value of the client's data segment, and (d) the ack value of the server's acknowledgment.

   <details>
   <summary>Answer</summary>

   (a) The SYN consumes one sequence number, so ack = 5,001. (b) seq = 5,001 and ack = 9,001. (c) An ACK segment carrying no data consumes no sequence number, so the first data segment also has seq = 5,001. (d) The server has received bytes 5,001-5,200, so ack = 5,201.

   </details>

3. **RTT estimation and timeout:** Currently EstimatedRTT = 100 ms and DevRTT = 5 ms, with α = 0.125 and β = 0.25. Sample RTTs of 106 ms, 120 ms, and 140 ms are measured in turn. Find EstimatedRTT, DevRTT, and TimeoutInterval after each sample, updating EstimatedRTT first and using that value in the DevRTT formula.

   <details>
   <summary>Answer</summary>

   After 106 ms: EstimatedRTT = 0.875 × 100 + 0.125 × 106 = 100.75 ms, DevRTT = 0.75 × 5 + 0.25 × |106 - 100.75| = 3.75 + 1.3125 = 5.0625 ms, and TimeoutInterval = 100.75 + 4 × 5.0625 = 121.0 ms. After 120 ms: EstimatedRTT = 0.875 × 100.75 + 0.125 × 120 ≈ 103.16 ms, DevRTT = 0.75 × 5.0625 + 0.25 × |120 - 103.16| ≈ 8.01 ms, and TimeoutInterval ≈ 103.16 + 32.03 ≈ 135.19 ms. After 140 ms: EstimatedRTT ≈ 0.875 × 103.16 + 0.125 × 140 ≈ 107.76 ms, DevRTT ≈ 0.75 × 8.01 + 0.25 × |140 - 107.76| ≈ 14.07 ms, and TimeoutInterval ≈ 107.76 + 56.26 ≈ 164.02 ms. As the samples grow, the deviation grows, so the timeout increases faster than the estimate.

   </details>

4. **Receive window:** The buffer allocated at the receiver is 10,000 bytes, and 4,000 bytes have been received and acknowledged but not yet pulled by the process. Find the rwnd the receiver advertises together with ackNo = 23,001 and the last byte number the sender can send. How does the result change if the sender's cwnd is 4,000 bytes?

   <details>
   <summary>Answer</summary>

   rwnd = buffer size - number of bytes waiting to be pulled = 10,000 - 4,000 = 6,000 bytes. The send window is the 6,000 bytes starting at byte 23,001, so the sender can send up to byte 29,000. If cwnd is 4,000 bytes, the window size becomes min(rwnd, cwnd) = 4,000 bytes, so the sender can send only up to byte 27,000.

   </details>

5. **ACK generation rules:** In a unidirectional transfer where the receiver has no data to send, state the rule that applies to each of the following four events and the receiver's action. (a) An expected segment arrives while all previous data has been acknowledged. (b) The next in-order segment arrives while the ACK of (a) is being delayed. (c) A segment with a higher-than-expected sequence number arrives. (d) A segment already received arrives again.

   <details>
   <summary>Answer</summary>

   (a) Rule 2: delay the ACK for up to 500 ms. (b) Rule 3: immediately send a cumulative ACK acknowledging both segments. (c) Rule 4: store the segment and immediately send a (duplicate) ACK announcing the next byte expected. (d) Rule 6: discard the segment and immediately send an ACK announcing the next byte expected.

   </details>

6. **Number of duplicate ACKs:** Explain why a TCP sender performs fast retransmit only after receiving three duplicate ACKs, not one or two.

   <details>
   <summary>Answer</summary>

   Duplicate ACKs arise not only when a segment is lost but also when segments are reordered within the network. If segments are only slightly out of order, one or two duplicate ACKs appear and then the missing segment arrives and fills the gap. Retransmitting on a single duplicate ACK would cause an unnecessary retransmission for every such simple reordering. Waiting for three reduces the chance of mistaking reordering for loss while still responding to actual loss much sooner than a timeout.

   </details>

7. **Sequence numbers in a half-close:** In the half-close of Figure 6, the client's FIN has seq = x and ack = y. After accepting the half-close, the server sends 500 bytes starting at byte y in one segment and then sends its FIN. Give the seq of the server's data segment and FIN, and the seq and ack of the client's last ACK.

   <details>
   <summary>Answer</summary>

   The server's ACK segment carries no data and consumes no sequence number, so the data segment has seq = y and carries bytes y to y + 499. The server's FIN therefore has seq = z = y + 500. The client's FIN consumed x, and no more data flows in that direction, so the client's last ACK has seq = x + 1 and ack = z + 1 = y + 501.

   </details>

8. **Shrinking the send window:** The receiver's last advertisement was ackNo = 1,000 and rwnd = 500. The next advertisement is to carry ackNo = 1,200. What is the minimum rwnd it must advertise so that the send window does not shrink? What should the receiver do if its receive buffer does not have that much space?

   <details>
   <summary>Answer</summary>

   It must satisfy new ackNo + new rwnd ≥ last ackNo + last rwnd, so 1,200 + rwnd ≥ 1,000 + 500, that is, rwnd ≥ 300. If the buffer does not have 300 bytes of space, the receiver must postpone its feedback until its process consumes enough data to satisfy the relationship. If it wants to stop receiving data for a while, it can send rwnd = 0 to shut down the window temporarily instead of shrinking it.

   </details>

---

<br>

## References

1. W. Eddy, Ed., "Transmission Control Protocol (TCP)," RFC 9293, Aug. 2022. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9293
