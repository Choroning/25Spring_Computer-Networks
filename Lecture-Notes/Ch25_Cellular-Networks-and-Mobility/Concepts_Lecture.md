# Chapter 25 — Cellular Networks and Mobility

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16
>
> Computer Networking: A Top-Down Approach, Kurose and Ross, Ch 7; TCP/IP Protocol Suite, Forouzan, Ch 10

> **Learning Objectives:**
> 1. Explain the components of 4G LTE (eNodeB, MME, S-GW, P-GW, HSS) and its all-IP core against the background of the 2G and 3G architectures
> 2. Trace, with addresses and TEIDs, how EPS bearers and GTP tunnels carry a UE's datagrams
> 3. Explain 5G NR, the service-based core (AMF, SMF, UPF), network slices, and the NSA and SA deployment options
> 4. Explain the concepts of home network, foreign network, and care-of address, and compare indirect and direct routing
> 5. Explain the agent discovery, registration, and data transfer phases of Mobile IP and its inefficiencies
> 6. Explain the LTE attach procedure and the handoff between base stations step by step, and explain the impact of wireless links and mobility on TCP

---

## Table of Contents

- [1. Cellular Internet Access](#1-cellular-internet-access)
  - [1.1 Generations of Cellular Technology](#11-generations-of-cellular-technology)
  - [1.2 2G and 3G: An Architecture That Started from the Telephone Network](#12-2g-and-3g-an-architecture-that-started-from-the-telephone-network)
  - [1.3 The 4G LTE Architecture](#13-the-4g-lte-architecture)
  - [1.4 Bearers and GTP Tunnels](#14-bearers-and-gtp-tunnels)
  - [1.5 The LTE Radio Access Network](#15-the-lte-radio-access-network)
  - [1.6 5G: NR and the Service-Based Core](#16-5g-nr-and-the-service-based-core)
- [2. Principles of Mobility Management](#2-principles-of-mobility-management)
  - [2.1 Degrees of Mobility](#21-degrees-of-mobility)
  - [2.2 Home Networks and Foreign Networks](#22-home-networks-and-foreign-networks)
  - [2.3 Addressing](#23-addressing)
- [3. Routing to a Mobile Node](#3-routing-to-a-mobile-node)
  - [3.1 Indirect Routing](#31-indirect-routing)
  - [3.2 Direct Routing](#32-direct-routing)
- [4. Mobile IP](#4-mobile-ip)
  - [4.1 Addresses and Agents in Mobile IP](#41-addresses-and-agents-in-mobile-ip)
  - [4.2 Agent Discovery](#42-agent-discovery)
  - [4.3 Registration](#43-registration)
  - [4.4 Data Transfer](#44-data-transfer)
  - [4.5 Inefficiency in Mobile IP](#45-inefficiency-in-mobile-ip)
- [5. Managing Mobility in Cellular Networks](#5-managing-mobility-in-cellular-networks)
  - [5.1 The LTE Attach Procedure](#51-the-lte-attach-procedure)
  - [5.2 Idle UEs and Paging](#52-idle-ues-and-paging)
  - [5.3 Handoff between Base Stations](#53-handoff-between-base-stations)
  - [5.4 Call Routing and the Anchor MSC in GSM](#54-call-routing-and-the-anchor-msc-in-gsm)
  - [5.5 Mobile IP, GSM, and LTE Compared](#55-mobile-ip-gsm-and-lte-compared)
- [6. Impact of Wireless and Mobility on Higher Layers](#6-impact-of-wireless-and-mobility-on-higher-layers)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Cellular Internet Access

The WiFi hotspots of Chapter 22 usually cover only a small area, between 10 and 100 meters in diameter. A cellular network covers a wide area and provides mobility that keeps a TCP connection alive while the user travels by bus or train. This section centers on the architectures of 4G LTE and 5G, and looks at 2G and 3G briefly as the background from which those architectures came.

### 1.1 Generations of Cellular Technology

> **Definition:** A **cell** is one of the geographic coverage areas into which the region covered by a cellular network is partitioned, and it has one base station that exchanges signals with the mobile devices in it.

> **Definition:** A **base station** is the device that exchanges radio signals with the mobile devices in a cell and connects them to the operator's wired network.

The term **cellular** comes from the fact that the region covered by the network is partitioned into cells, usually drawn as hexagons. The operator's wired network behind the base stations, which handles user authentication, mobility management, and the connection to external networks, is called the **core network**. Cellular technology is classified into **generations** by its radio access method and the architecture of its core network.

| Generation | Representative standard | Characteristics |
|:-----|:-----|:-----|
| 1G | Analog systems | Analog FDMA systems for voice only |
| 2G | GSM | Digital voice system; a data service (GPRS) was added later |
| 3G | UMTS | Voice carried by a circuit-switched core, data by a separate packet-switched core |
| 4G | LTE | An all-IP core that carries both voice and data in IP datagrams |
| 5G | NR, 5GC | A new radio access technology and a service-based core, defined from 3GPP Release 15 [1] |

*Table 1. Generations of cellular technology*

The standards from 3G onward are developed by the **3rd Generation Partnership Project (3GPP)**.

### 1.2 2G and 3G: An Architecture That Started from the Telephone Network

2G **GSM (Global System for Mobile Communications)** is a network for voice calls. The **mobile switching center (MSC)** handles user authorization, call setup, and handoff, and a gateway MSC connects the operator's network to the public telephone network. It uses circuit switching (Chapter 1), which reserves resources along the path for each call, and the radio segment combines FDM and TDM (Chapter 18) to carry eight calls in each 200 kHz frequency band.

3G **UMTS (Universal Mobile Telecommunications Service)** left the existing voice core untouched and added a packet-switched core beside it for Internet access. A radio network controller (RNC) controls the base stations (Node Bs) and sends voice to the MSC and data to the SGSN (Serving GPRS Support Node). The SGSN exchanges datagrams with the GGSN (Gateway GPRS Support Node), the gateway that meets the Internet.

In this architecture, the operator must run two core networks, and voice still occupies a circuit for each call. 4G removed the voice core and merged the core into a single IP network.

### 1.3 The 4G LTE Architecture

The 3GPP 4G standard **LTE (Long-Term Evolution)** changed two things from 3G. It made the core network a single IP network, and it redesigned the radio access network (Section 1.5).

> **Definition:** **UE (user equipment)** is the 3GPP term for a user device, such as a smartphone, that attaches to a cellular network.

> **Definition:** An **eNodeB** is the LTE base station, which allocates radio resources and decides handoffs by itself, without a separate controller such as the 3G RNC.

> **Definition:** The **EPC (Evolved Packet Core)** is the LTE core network, an all-IP network in which all components communicate over IP.

```mermaid
graph LR
    UE(("UE")) -. "radio" .- ENB["eNodeB A"]
    ENB -- "X2" --- ENB2["eNodeB B"]
    ENB == "data plane (S1 tunnel)" === SGW["S-GW"]
    SGW == "data plane (S5 tunnel)" === PGW["P-GW"]
    PGW --- INET["Internet"]
    ENB -- "control plane" --- MME["MME"]
    MME -- "control plane" --- HSS["HSS"]
    MME -- "control plane" --- SGW
```

*Figure 1. The LTE radio access network and the EPC*

| Component | Role |
|:-----|:-----|
| eNodeB | Allocates radio resources to UEs and relays a UE's datagrams over the tunnel to the S-GW. It connects directly to neighboring eNodeBs over the X2 interface [2] |
| MME (Mobility Management Entity) | The center of the control plane. It handles UE authentication and authorization, location tracking and paging of idle UEs, selection of the S-GW and P-GW, and bearer setup [3]. User data does not pass through the MME |
| S-GW (Serving Gateway) | The gateway where the tunnel from the eNodeB ends in the data plane. It is the mobility anchor that stays the same when the UE changes eNodeBs [3] |
| P-GW (Packet Data Network Gateway) | The gateway that meets external packet data networks such as the Internet. It allocates the UE's IP address [3] |
| HSS (Home Subscriber Server) | The subscriber database of the operator to which the UE subscribes. It holds authentication and subscription information and records the MME that is serving the UE |

*Table 2. Main components of the LTE architecture*

Two points about this architecture deserve attention.

- **All-IP:** Both voice and data travel between the UE and the P-GW in IP datagrams. There is no circuit-switched core for voice.
- **Separation of the data plane and the control plane:** As with the two planes of the IP network layer (Chapter 10), user data passes through the eNodeB, S-GW, and P-GW, and control signaling is handled by the MME and HSS. When more users exhaust the data forwarding capacity, only gateways need to be added, and when attach requests surge, only MMEs need to be added.

### 1.4 Bearers and GTP Tunnels

The IP address a UE receives belongs to an address block managed by the P-GW. The Internet therefore routes datagrams destined for the UE to the P-GW, whichever cell the UE is in. From the P-GW to the eNodeB where the UE is, datagrams are carried not by forwarding on the destination address but by tunnels (Chapter 24).

> **Definition:** An **EPS bearer** is a set of traffic flows between a UE and a P-GW that receives the same quality-of-service treatment.

> **Definition:** **GTP (GPRS Tunneling Protocol)** is the 3GPP tunneling protocol that attaches a GTP header to a user's IP datagram and wraps it again in UDP and IP to carry it between two nodes of a cellular network.

> **Definition:** A **TEID (tunnel endpoint identifier)** is the value carried in the GTP header that the receiving node uses to tell which tunnel the packet belongs to.

When a UE attaches to the network, one **default bearer** is created and kept for as long as the UE stays attached, and **dedicated bearers** are added for traffic that needs a different quality, such as voice [3]. One bearer is the concatenation of a radio bearer between the UE and the eNodeB, an S1 bearer between the eNodeB and the S-GW, and an S5 bearer between the S-GW and the P-GW [3]. The S1 and S5 bearers are GTP tunnels, and the eNodeB and the S-GW join the adjacent segments one to one.

**Example.** A UE that received the address 10.20.0.7 from the P-GW is in the cell of eNodeB A (10.1.1.1). The address of the S-GW is 10.2.0.1 and that of the P-GW is 10.3.0.1. The server 203.0.113.5 on the Internet sends a 1,400-byte datagram to the UE.

```text
  (a) server -> P-GW, 1,400 bytes
      [ IP 203.0.113.5 -> 10.20.0.7 | payload ]

  (b) P-GW -> S-GW (S5 bearer), 1,436 bytes
      [ IP 10.3.0.1 -> 10.2.0.1 | UDP 2152 | GTP TEID 0x2002 | IP 203.0.113.5 -> 10.20.0.7 | payload ]

  (c) S-GW -> eNodeB A (S1 bearer), 1,436 bytes
      [ IP 10.2.0.1 -> 10.1.1.1 | UDP 2152 | GTP TEID 0x5001 | IP 203.0.113.5 -> 10.20.0.7 | payload ]

  (d) eNodeB A -> UE (radio bearer)
      [ IP 203.0.113.5 -> 10.20.0.7 | payload ]
```

*Figure 2. A downlink datagram passing through two GTP tunnels*

1. Datagram (a) from the server arrives at the P-GW according to its destination, 10.20.0.7.
2. The P-GW finds the bearer this datagram belongs to and attaches a GTP header (TEID 0x2002), a UDP header (destination port 2152), and an outer IP header (destination S-GW) to the whole datagram to make (b). GTP uses UDP port 2152 and the GTP header is at least 8 bytes [4], so with a 20-byte IPv4 header without options and an 8-byte UDP header the size is 1,400 + 8 + 8 + 20 = 1,436 bytes.
3. The S-GW identifies the bearer from TEID 0x2002, removes the outer headers, attaches new headers for the tunnel to eNodeB A (TEID 0x5001), and sends (c).
4. eNodeB A sends the original datagram (d) to the UE over the radio bearer that corresponds to TEID 0x5001.

The uplink passes through the UE, eNodeB A, S-GW, and P-GW in the reverse order, and the P-GW removes the tunnel headers and sends the original datagram out to the Internet.

> **Caution:** **Outer-header addresses and TEIDs.** The routers of the EPC forward on the outer IP header only, so the UE's address 10.20.0.7 is not used to choose paths inside the EPC. Also, a TEID is chosen not by the sender but by the receiver, which tells it to its peer in a control-plane message [4]. In Figure 2, 0x5001 was chosen by eNodeB A and 0x2002 by the S-GW. What changes when the UE changes base stations is exactly the outer destination address and the TEID of (c) (Section 5.3).

### 1.5 The LTE Radio Access Network

The LTE downlink channel uses **orthogonal frequency division multiplexing (OFDM)** [2]. OFDM divides the channel into many closely spaced subcarriers whose signals are designed to interfere very little with one another (to be orthogonal). Time is divided into 10 ms frames and 0.5 ms slots within them, and the eNodeB allocates one or more slots on one or more frequencies to each active UE.

```text
  frequency
    f4 │    │ ## │    │    │ ## │    │    │    │ ...
    f3 │ ## │    │    │ ## │    │    │    │ ## │ ...
    f2 │    │    │ ## │    │    │ ## │    │    │ ...
    f1 │    │    │    │    │    │    │ ## │    │ ...
       └────┴────┴────┴────┴────┴────┴────┴────┴──► time (one cell = 0.5 ms)
  ## : slots allocated to one UE (eight here)
```

*Figure 3. Eight 0.5 ms slots allocated to one UE over four frequencies*

The more slots a UE is allocated, the higher its transmission rate. Which UE receives a slot is not mandated by the standard but decided by the scheduling algorithm of the eNodeB, which can, for example, give slots to the UEs whose channel is good at that moment to raise the total throughput.

### 1.6 5G: NR and the Service-Based Core

5G is the system defined from 3GPP Release 15 [1], and it consists of a new radio access technology and a new core network, the **5GC (5G Core)**.

> **Definition:** **NR (New Radio)** is the radio access technology of 5G.

> **Definition:** A **service-based architecture** is the architecture of the 5GC, in which a control-plane network function offers its functionality as services and other authorized network functions invoke those services.

**NR.** The NR base station is called a **gNB**. NR also uses OFDM [5]. LTE uses a subcarrier spacing of 15 kHz as its basis [2], whereas NR can use several subcarrier spacings obtained by multiplying a reference spacing by an integer [5]. A wider subcarrier spacing shortens the duration of a symbol, the unit of signal sent at one time, so it suits high frequencies with wide bands and services that need short delay. The licensed bands range from 600 MHz to 39 GHz [1]. High frequencies offer wide bands, but their radio waves do not travel far, so cells become smaller.

**5GC.** In the EPC, each fixed pair of nodes, such as the MME and the S-GW, had a dedicated interface. In the 5GC, the control-plane network functions interact only through service-based interfaces [6]. When one function is modified or scaled out, the users of its services need not change, so network functions are easy to deploy and scale separately as software.

| Role | LTE (EPC) | 5G (5GC) |
|:-----|:-----|:-----|
| Base station | eNodeB | gNB |
| Attach, authentication, mobility management | MME | AMF (Access and Mobility Management Function) |
| Session management, UE IP address allocation, control of the data plane | MME, control functions of the S-GW and P-GW | SMF (Session Management Function) |
| Forwarding of user data, mobility anchor | Forwarding functions of the S-GW and P-GW | UPF (User Plane Function) |
| Subscriber data | HSS | UDM (Unified Data Management) |

*Table 3. Correspondence between LTE and 5G components*

In Table 3, the 5GC splits the gateways of the EPC into a control function (SMF) and a forwarding function (UPF). The SMF selects and controls UPFs, and a UPF forwards packets as instructed [6], so the separation of the two planes reaches inside the gateways. In the data plane, a GTP tunnel connects the gNB and the UPF, as in LTE [6].

> **Definition:** A **network slice** is a logical network that provides specific network capabilities and network characteristics [6].

On one physical infrastructure, an operator can create a slice for smartphones and a separate slice for factory control that needs short delay, and assign different network functions and resources to each slice.

**NSA and SA.** There are two deployment options, depending on which core the NR base station connects to.

- **NSA (non-standalone):** The UE is connected to an LTE eNodeB and an NR base station at the same time, and the core network is the existing EPC [1], [7]. The eNodeB provides the control-plane connection to the core, and the NR base station adds data transmission capacity [7]. The operator obtains the transmission rates of NR first, without changing the core.
- **SA (standalone):** The gNB connects directly to the 5GC. The full set of 5G Phase 1 services is supported only in this option [1].

```mermaid
graph LR
    subgraph NSA["NSA"]
        UE1(("UE")) -. "control, data" .- ENB["eNodeB (LTE)"]
        UE1 -. "data" .- ENGNB["NR base station"]
        ENB --- ENGNB
        ENB --- EPC["EPC"]
        ENGNB --- EPC
    end
    subgraph SA["SA"]
        UE2(("UE")) -. "control, data" .- GNB["gNB (NR)"]
        GNB --- C5G["5GC"]
    end
```

*Figure 4. The NSA and SA deployment options of 5G*

> **Caution:** **NR access and the 5GC are separate things.** A UE in the NSA option exchanges data over NR, yet its core is the EPC. The service-based architecture and network slices are functions of the 5GC, so they are available only in the SA option.

---

<br>

## 2. Principles of Mobility Management

In the broadest sense, a **mobile node** is one that changes its point of attachment to the network over time. Because the term mobility has many meanings in the computer and telephony worlds, the dimensions of mobility are considered first.

### 2.1 Degrees of Mobility

```mermaid
graph LR
    A["Moves only within the same access network<br/>(no mobility at the network layer)"] --> B["Moves between access networks<br/>but disconnects while moving"] --> C["Moves between access networks<br/>while keeping connections"]
```

*Figure 5. Degrees of mobility from the network layer's point of view (mobility increases to the right)*

- **Movement within the same access network:** A user carrying a laptop with a wireless NIC around a building is not mobile from the network layer's perspective, as in Section 10.1 of Chapter 22. If the user stays associated with the same AP regardless of location, the user is not mobile even from the link layer's perspective.
- **Movement with disconnection:** A user who takes a laptop from an office or dormitory to a café or classroom and wants to connect to the network in the new location is mobile, but does not need to keep a connection while moving between points of attachment.
- **Movement keeping connections:** A user driving at 150 km/h on a highway, passing through several wireless access networks while wanting to keep an uninterrupted TCP connection to a remote application, is definitely mobile.

Whether a mobile node's address must always stay the same depends strongly on the applications being run.

- **When keeping the address helps:** For the driver who wants to keep an uninterrupted TCP connection, keeping the same IP address is convenient. An Internet application needs the IP address and port number of the remote entity (Chapter 3), so if the mobile entity keeps its IP address as it moves, mobility is invisible to the application. This transparency is valuable: the application need not worry about a changing IP address, and the same code serves mobile and nonmobile connections. Mobile IP (Section 4) provides this transparency. The phone number of a mobile phone, essentially the phone's network-layer address, also stays the same as it travels from one provider's network to another.
- **When the address does not matter:** A user who turns off an office laptop, takes it home, and powers it up to work there mostly as a client of client-server applications such as e-mail and Web browsing does not much care about the laptop's IP address. An address temporarily allocated by the home ISP is fine, and DHCP (Chapter 12) already provides this.

> **Note:** **Limits of changing the address.** The simple approach of having a mobile host obtain a new address with DHCP whenever it moves to a new network has drawbacks. The configuration files must be changed, the computer must be rebooted each time it moves, and the DNS tables (Chapter 5) must be revised so that other hosts in the Internet learn of the change. Above all, the ports and IP addresses of the client and server must stay constant for the duration of a connection, so moving during a transmission interrupts the data exchange. Using two addresses (Section 2.3) is therefore more feasible.

If there is no fixed infrastructure to which a mobile user can connect, two users within communication range of each other need to establish a connection without any other network-layer infrastructure. This is the ad hoc networking of Chapter 22 and is beyond the scope of this chapter.

### 2.2 Home Networks and Foreign Networks

The problem of a mobile user keeping connections while moving between networks can be compared to a person. A young adult who moves out of the family home lives in a series of dormitories and apartments, often changing addresses. How can an old friend who wants to get in touch find the current address? A common way is to contact the family. A mobile young adult usually registers the current address with the family, so the family home, with its permanent address, becomes the first place others go to communicate with the mobile adult. Later communication may be **indirect**, with mail sent to the parents' home and forwarded, or **direct**, with mail sent directly to the address obtained from the parents.

> **Definition:** A **home network** is the network that is the permanent home of a mobile node such as a laptop or smartphone.

> **Definition:** A **home agent** is the entity within the home network that performs mobility management functions on behalf of the mobile node, usually a router attached to the home network.

For a mobile professional, the home network might be the company network. When the mobile node leaves the company and attaches to a network elsewhere, that network also needs an entity that helps with mobility.

> **Definition:** A **foreign network** is the network in which the mobile node currently resides, also called the visited network.

> **Definition:** A **foreign agent** is the entity within the foreign network that helps the mobile node with mobility management functions, usually a router attached to the foreign network.

For a mobile professional, the visited network might be that of a colleague being visited. The entity wishing to communicate with the mobile node is called the **correspondent**. Agents may be collocated with routers, for example as processes running on routers, or may run on other hosts or servers in the network. The agent functions are performed in the application layer, so an agent is both a router and a host.

```mermaid
graph LR
    subgraph HOME["Home network 128.119.40/24"]
        HA["Home agent"]
    end
    subgraph WAN["Wide area network"]
        R(("Routers"))
    end
    subgraph VISIT["Visited network 79.129.13/24"]
        FA["Foreign agent"]
        MN["Mobile node<br/>permanent address 128.119.40.186<br/>care-of address 79.129.13.2"]
    end
    CORR["Correspondent"] --- R
    HA --- R
    R --- FA
    FA --- MN
```

*Figure 6. Initial elements of a mobile network architecture*

### 2.3 Addressing

To make mobility transparent to applications, it is desirable for a mobile node to keep its address as it moves between networks. When the mobile node resides in a foreign network, all traffic addressed to its permanent address must be routed to the foreign network. Two ways of doing this can be considered.

- **Announcing through routing:** The foreign network advertises to its neighbors a highly specific route (more-specific route, longest prefix matching of Chapter 13) to the mobile node's permanent address, and the neighbors propagate this information through the normal routing-update procedure. When the mobile node moves to another foreign network, the new foreign network advertises a new route and the old one withdraws its route. This solves two problems at once without significant changes to the network-layer infrastructure, but scalability is a major drawback: routers would have to maintain forwarding table entries for potentially millions of mobile nodes and update them as the nodes move.
- **Handling it at the edge:** As a recurring theme of Internet architecture, mobility functionality is pushed from the network core to the network edge. This is the approach adopted in practice. Just as parents track their child's location, the home agent tracks the foreign network in which the mobile node resides. A protocol between the mobile node (or a foreign agent representing it) and the home agent is needed to update the location.

> **Definition:** A **care-of address (COA)** is the temporary address that a mobile node uses while residing in a foreign network, whose network portion matches that of the foreign network.

The conceptually simplest approach is to locate foreign agents at the edge routers of the foreign network. A foreign agent has two roles.

1. It creates for the mobile node a care-of address whose network portion matches the foreign network. The mobile node thus has two addresses: its **permanent address**, or **home address** (analogous to the family home of the mobile youth), and its care-of address, sometimes called the foreign address (analogous to the address of the house where the youth now lives). In Figure 6, the permanent address of the mobile node is 128.119.40.186, and while visiting network 79.129.13/24 its care-of address is 79.129.13.2.
2. It informs the home agent that the mobile node resides in its network with the given care-of address. The care-of address is used to reroute datagrams to the mobile node through the foreign agent.

The mobile node can also take on the responsibilities of the foreign agent itself. For example, it can obtain a care-of address in the foreign network with a protocol such as DHCP and inform the home agent of it on its own. A care-of address obtained this way is called a **colocated care-of address**. With a colocated care-of address, the mobile host can move to any network without worrying about the availability of a foreign agent, but it needs extra software to act as its own foreign agent. The dual addressing of home address and care-of address must also be transparent to the application programs.

---

<br>

## 3. Routing to a Mobile Node

Having the home agent know the care-of address solves only part of the problem. Only the home agent, not the network-wide routers, knows the mobile node's location, so simply addressing a datagram to the mobile node's permanent address and handing it to the network-layer infrastructure is not enough. There are two approaches.

### 3.1 Indirect Routing

> **Definition:** **Indirect routing** is the approach in which the home agent intercepts datagrams sent by a correspondent to the mobile node's permanent address and tunnels them to the care-of address, and the foreign agent delivers them to the mobile node.

```mermaid
graph LR
    CORR["Correspondent"] -- "1: sent to the permanent address" --> HA["Home agent"]
    HA -- "2: encapsulated and forwarded to the COA" --> FA["Foreign agent"]
    FA -- "3: decapsulated and forwarded" --> MN["Mobile node"]
    MN -- "4: sent directly to the correspondent" --> CORR
```

*Figure 7. Indirect routing to a mobile node*

1. The correspondent addresses the datagram to the mobile node's permanent address, unaware of whether the mobile node is in its home network or visiting a foreign network. Mobility is thus completely transparent to the correspondent. The datagram is routed as usual to the mobile node's home network.
2. Besides interacting with a foreign agent to track the mobile node's care-of address, the home agent has another important job. It watches for arriving datagrams addressed to nodes whose home network is its own but that currently reside in a foreign network, and intercepts them. The home agent forwards the datagram to the foreign agent using the mobile node's care-of address.
3. The foreign agent forwards the received datagram to the mobile node.
4. Since the mobile node knows the correspondent's address, it sends its datagrams directly to the correspondent without going through the home agent, using its own permanent address as the source address and the correspondent's address as the destination.

Looking at step 2 in more detail, the home agent must use the care-of address as the destination so that the network layer routes the datagram to the foreign network. On the other hand, the application receiving the datagram should be unaware that it was forwarded through the home agent, so the correspondent's datagram should be left intact. Both goals are met by **encapsulation**.

```text
  (a)
  ┌──────────────────────┬─────────────┐
  │ dest: 128.119.40.186 │   payload   │
  └──────────────────────┴─────────────┘

  (b)
  ┌───────────────────┬──────────────────────┬─────────────┐
  │ dest: 79.129.13.2 │ dest: 128.119.40.186 │   payload   │
  └───────────────────┴──────────────────────┴─────────────┘
```

*Figure 8. Encapsulation by the home agent and decapsulation by the foreign agent*

In Figure 8, (a) is the original datagram that the correspondent sent to the permanent address, and (b) is the datagram to which the home agent has added an outer header whose destination is the care-of address. The foreign agent removes the outer header from (b) and delivers (a) to the mobile node.

The home agent places the correspondent's entire original datagram inside a new, larger datagram and sends this larger datagram to the mobile node's care-of address. The foreign agent, which owns the care-of address, receives it and decapsulates it, that is, extracts the correspondent's original datagram from the encapsulating datagram and forwards it to the mobile node. This encapsulation and decapsulation is the same concept as the **tunneling** used to carry IPv6 over IPv4 networks in Chapter 24 (tunneling is also covered in Chapter 26).

Supporting mobility with indirect routing requires the following new network-layer functionality.

| Functionality | Content |
|:-----|:-----|
| Mobile-node-to-foreign-agent protocol | The mobile node registers with the foreign agent when attaching to the foreign network and deregisters when it leaves |
| Foreign-agent-to-home-agent registration protocol | The foreign agent registers the mobile node's COA with the home agent; it need not explicitly deregister the COA, because the registration of a new COA when the node moves takes care of it |
| Home-agent encapsulation protocol | Encapsulates the correspondent's original datagram in a datagram addressed to the COA and forwards it |
| Foreign-agent decapsulation protocol | Extracts the correspondent's original datagram from the encapsulating datagram and forwards it to the mobile node |

*Table 4. Network-layer functionality required for indirect routing*

Consider the case in which the mobile node is attached to foreign network A, has registered a COA in A with its home agent, and is receiving datagrams routed indirectly through its home agent. When the mobile node moves to foreign network B and registers with B's foreign agent, that agent informs the home agent of the new COA. From then on, the home agent reroutes datagrams to B. Mobility is transparent to the correspondent, since datagrams go through the same home agent before and after the move. As long as the time between the mobile node's disconnection from A and its registration of a new COA in B is short, few datagrams are lost. End-to-end connections can also lose datagrams to network congestion (Chapter 9), so occasional loss when a node moves is by no means a catastrophic problem. If loss-free communication is required, upper-layer mechanisms recover from loss, whether it results from congestion or from mobility.

### 3.2 Direct Routing

> **Definition:** **Triangle routing** is the inefficiency of indirect routing in which datagrams addressed to the mobile node are routed first to the home agent and then to the foreign network, even when a much more efficient route exists between the correspondent and the mobile node.

In the worst case of indirect routing, a mobile user visiting a colleague's foreign network sits side by side with the colleague and exchanges data over the network, and the colleague's datagrams travel to the mobile user's home agent and back again to the foreign network.

> **Definition:** **Direct routing** is the approach in which a correspondent agent in the correspondent's network learns the mobile node's care-of address by querying the home agent and then tunnels datagrams directly to the care-of address.

```mermaid
graph LR
    CORR["Correspondent"] --- CA["Correspondent agent"]
    CA -- "1: query for the COA" --> HA["Home agent"]
    HA -- "2: COA reply" --> CA
    CA -- "3: tunneled directly to the COA" --> FA["Foreign agent"]
    FA -- "4: forwarded" --> MN["Mobile node"]
```

*Figure 9. Direct routing to a mobile user*

Direct routing removes the inefficiency of triangle routing, at the cost of additional complexity. Just as the mobile node can perform the function of the foreign agent, the correspondent itself can perform the function of the correspondent agent. Direct routing introduces two new challenges.

- **Location protocol:** A mobile-user location protocol is needed for the correspondent agent to query the home agent for the mobile node's COA.
- **Forwarding while moving:** With indirect routing, when the mobile node moved to another foreign network, only the COA at the home agent had to be updated. With direct routing, the correspondent agent queries the home agent for the COA only once, at the start of the session. Updating the COA at the home agent, though necessary, is therefore not enough to route data to the mobile node's new foreign network.

One could create a new protocol to notify the correspondent of the changing COA, but the solution adopted in practice in GSM networks uses an **anchor foreign agent**.

```mermaid
sequenceDiagram
    participant CA as Correspondent agent
    participant AFA as Anchor foreign agent
    participant NFA as New foreign agent
    participant MN as Mobile node
    CA->>AFA: 1: tunnel to the COA from the session start
    Note over MN: 2: moves to a new foreign network
    MN->>NFA: 3: registers with the new foreign agent
    NFA->>AFA: 4: informs it of the mobile node's new COA
    CA->>AFA: later datagrams also go to the anchor
    AFA->>NFA: 5: re-encapsulated and forwarded to the new COA
    NFA->>MN: forwarded
```

*Figure 10. A mobile node moving between networks with direct routing*

1. The foreign agent in the foreign network where the mobile node was located when the session first started is called the anchor foreign agent. Data are currently being forwarded to this foreign network.
2. The mobile node moves to a new foreign network.
3. The mobile node registers with the new foreign agent.
4. The new foreign agent provides the anchor foreign agent with the mobile node's new COA.
5. When the anchor foreign agent receives an encapsulated datagram for the departed mobile node, it re-encapsulates the datagram and forwards it to the mobile node using the new COA. If the mobile node later moves yet again, the foreign agent in the newly visited network contacts the anchor foreign agent to set up forwarding to that network.

---

<br>

## 4. Mobile IP

**Mobile IP** is the set of Internet architecture and protocols for supporting mobility. It is a flexible and complex standard, supporting operation with or without a foreign agent, several ways for agents and mobile nodes to discover each other, the use of single or multiple care-of addresses, and several forms of encapsulation. The Mobile IP architecture contains the elements of Section 3, such as home agents, foreign agents, care-of addresses, and encapsulation and decapsulation. The Mobile IPv4 standard, published in 2002 and revised in 2010 [8], uses **indirect routing** to the mobile node.

> **Note:** **Deployment of Mobile IP.** RFC 6301, which surveyed the mobility support protocols of the IETF in 2011, states that few of the protocols it surveys (Mobile IP is one of those surveyed) have been deployed in commercial networks, and gives the complexity of the protocols as one of the reasons [8]. Cellular networks implemented the same principles with GTP tunnels (Sections 1.4 and 5).

The Mobile IP standard consists of three main pieces, that is, three phases that a mobile host goes through to communicate with a remote host.

| Phase | Content |
|:-----|:-----|
| Agent discovery | Protocols for a home or foreign agent to advertise its services to mobile nodes, and for mobile nodes to solicit the services of an agent |
| Registration with the home agent | Protocols for the mobile node or foreign agent to register and deregister COAs with the mobile node's home agent |
| Indirect routing of datagrams (data transfer) | The manner in which the home agent forwards datagrams to mobile nodes, including forwarding rules, rules for handling errors, and several forms of encapsulation |

*Table 5. The three phases of Mobile IP*

Security is prominent throughout the Mobile IP standard. For example, authentication of the mobile node is clearly needed, because a malicious user who registered a bogus care-of address with a home agent could have all datagrams addressed to an IP address redirected to itself. Mobile IP achieves security with the techniques covered in Chapter 26.

### 4.1 Addresses and Agents in Mobile IP

An IP address consists of a prefix and a suffix, and the prefix associates a host with a network (Chapter 12). For example, 10.3.4.24/8 defines a host attached to network 10.0.0.0/8. Routers use the prefix to deliver a packet to that network, so the original IP addressing assumes a **stationary host** attached to one network. That is, a host in the Internet does not have an address it can carry from place to place; the address is valid only while the host is attached to that network.

Mobile IP gives a mobile host two addresses.

- **Home address:** It is permanent and associates the host with its home network. An example is the home address 131.5.24.8/16 on the home network 131.5.0.0/16.
- **Care-of address:** It is temporary and associated with the foreign network, and it changes as the host moves from one network to another. An example is the care-of address 14.13.16.9/8 while visiting the foreign network 14.0.0.0/8. A mobile host receives its care-of address during the agent discovery and registration phases when it visits a foreign network.

Making the change of address transparent to the rest of the Internet requires a home agent and a foreign agent. The home agent is usually a router attached to the mobile host's home network; when a remote host sends a packet to the mobile host, it receives the packet on the mobile host's behalf and sends it to the foreign agent. The foreign agent is usually a router attached to the foreign network; it receives the packets sent by the home agent and delivers them to the mobile host.

### 4.2 Agent Discovery

A Mobile IP node arriving at a new network, whether attaching to a foreign network or returning to its home network, must learn the identity of the corresponding foreign or home agent. It is the discovery of a new foreign agent with a new network address that lets the mobile node's network layer learn that it has moved into a new foreign network. A mobile host must discover its home agent before it leaves its home network and a foreign agent after it moves to a foreign network, learning the care-of address together with the foreign agent's address. Agent discovery can be done in two ways.

**Agent advertisement:** A foreign or home agent advertises its services using an extension of the existing router discovery protocol. The agent periodically broadcasts on all links to which it is connected an ICMP message (Chapter 16) with a type field of 9 (router advertisement). This message contains the IP address of the router (that is, the agent), letting the mobile node learn the agent's IP address. Mobile IP does not define a new packet type for agent advertisement; it appends a mobility agent advertisement extension to the ICMP router advertisement packet.

```text
  Mobility agent advertisement extension appended to an ICMP router advertisement (type = 9)

  0                8                16                             31
  ┌────────────────┬────────────────┬───────────────────────────────┐
  │  Type = 16     │    Length      │        Sequence number        │
  ├────────────────┴────────────────┼────────────────┬──────────────┤
  │       Registration lifetime     │ R B H F M G r T│   Reserved   │
  ├─────────────────────────────────┴────────────────┴──────────────┤
  │                 0 or more care-of addresses                     │
  └─────────────────────────────────────────────────────────────────┘
```

*Figure 11. ICMP router advertisement message with the mobility agent advertisement extension*

The important fields of the extension are as follows.

| Field | Content |
|:-----|:-----|
| Type | 16 (mobility agent advertisement extension) |
| Length | Total length of the extension message (not the length of the ICMP advertisement message) |
| Sequence number | Message number; the recipient uses it to determine whether a message has been lost |
| Lifetime | Number of seconds the agent will accept requests; all 1s means infinite |
| R (registration required) | A mobile user in this network must register with a foreign agent; it cannot obtain a COA itself, for example with DHCP, and act as its own foreign agent |
| B | The agent is busy and does not accept registrations at the moment |
| H (home agent) | The agent is a home agent for the network in which it resides |
| F (foreign agent) | The agent is a foreign agent for the network in which it resides |
| M, G (encapsulation) | Whether a form of encapsulation other than IP-in-IP (minimal encapsulation, GRE) is used |
| Care-of addresses | List of care-of addresses provided by the foreign agent; the mobile node chooses one when registering with its home agent, and only a foreign agent uses this field |

*Table 6. Important fields of the mobility agent advertisement extension*

**Agent solicitation:** A mobile node that has moved to a new network and has not received an agent advertisement, or that wants to learn about agents without waiting for one, can broadcast an agent solicitation message, which is simply an ICMP message with type value 10 (router solicitation). An agent receiving the solicitation unicasts an agent advertisement directly to the mobile node, which then proceeds as if it had received an unsolicited advertisement. Agent solicitation also uses the ICMP router solicitation packet rather than a new packet type.

### 4.3 Registration

A mobile host that has moved to a foreign network and discovered the foreign agent must register. Registration has four aspects.

1. The mobile host must register itself with the foreign agent.
2. The mobile host must register itself with its home agent. This is normally done by the foreign agent on behalf of the mobile host.
3. The mobile host must renew its registration if it has expired.
4. The mobile host must cancel its registration (deregister) when it returns home.

Registration through the foreign agent involves the following four steps.

```mermaid
sequenceDiagram
    participant MN as Mobile node
    participant FA as Foreign agent
    participant HA as Home agent
    FA->>MN: Agent advertisement (COA 79.129.13.2)
    MN->>FA: 1: Registration request (COA, HA, MA, lifetime 9999, ID 714)
    FA->>HA: 2: Relayed registration request (COA, HA, MA, encapsulation format, lifetime 9999, ID 714)
    Note over HA: 3: binds the permanent address to the COA after authentication and checks
    HA->>FA: 3: Registration reply (HA, MA, lifetime 4999, ID 714)
    FA->>MN: 4: Relayed registration reply
```

*Figure 12. Agent advertisement and Mobile IP registration*

1. Having received a foreign agent advertisement, the mobile node sends a Mobile IP **registration request** to the foreign agent. The registration message is carried in a UDP datagram sent to port 434. It carries a COA advertised by the foreign agent, the address of the home agent (HA), the permanent address of the mobile node (MA), the requested lifetime of the registration, and a 64-bit registration identification. The registration lifetime is the number of seconds that the registration is valid; if it is not renewed at the home agent within that time, the registration becomes invalid. The registration identifier acts like a sequence number and matches a received registration reply with a registration request.
2. The foreign agent receives the registration message and records the mobile node's permanent IP address. It now knows that it should look for datagrams containing an encapsulated datagram whose destination address matches the permanent address of the mobile node. The foreign agent then sends a Mobile IP registration message (again in a UDP datagram) to port 434 of the home agent, containing the COA, HA, MA, requested encapsulation format, requested registration lifetime, and registration identification. The home agent learns the foreign agent's address from the source address of this relayed packet.
3. The home agent receives the registration request and checks its authenticity and correctness. It binds the mobile node's permanent IP address to the COA; from then on, datagrams arriving at the home agent for the mobile node are encapsulated and tunneled to the COA. The home agent sends a Mobile IP **registration reply** containing the HA, MA, the actual registration lifetime, and the registration identification of the request being satisfied.
4. The foreign agent receives the registration reply and forwards it to the mobile node.

Registration is then complete, and the mobile node can receive datagrams sent to its permanent address. In Figure 12, the home agent specifies a lifetime smaller than the one requested by the mobile node. A foreign agent need not explicitly deregister a COA when a mobile node leaves its network; this happens automatically when the mobile node moves to a new network (another foreign network or its home network) and registers a new COA.

```text
  Registration request
  0               8               16                              31
  ┌───────────────┬───────────────┬───────────────────────────────┐
  │   Type = 1    │     Flag      │           Lifetime            │
  ├───────────────┴───────────────┴───────────────────────────────┤
  │                         Home address                          │
  ├───────────────────────────────────────────────────────────────┤
  │                      Home agent address                       │
  ├───────────────────────────────────────────────────────────────┤
  │                        Care-of address                        │
  ├───────────────────────────────────────────────────────────────┤
  │                  Identification (64 bits)                     │
  ├───────────────────────────────────────────────────────────────┤
  │                         Extensions ...                        │
  └───────────────────────────────────────────────────────────────┘
```

*Figure 13. Format of a registration request*

- **Type:** 1 for a request message and 3 for a reply message.
- **Flag:** Defines forwarding information, such as whether the home agent should retain the prior care-of address, tunnel broadcast messages, whether a colocated care-of address is used, and whether minimal encapsulation or GRE should be used. In a reply, a Code field in this position shows the result of the request (acceptance or denial).
- **Lifetime:** The number of seconds the registration is valid. All 0s requests deregistration, and all 1s means an infinite lifetime.
- **Home address, Home agent address, Care-of address:** The permanent (first) address of the mobile host, the address of the home agent, and the temporary (second) address of the mobile host. A reply does not need the care-of address field.
- **Identification:** A 64-bit number inserted into the request by the mobile host and repeated in the reply, matching a request with a reply.
- **Extensions:** Variable-length extensions that let the home agent authenticate the mobile node (Chapter 26).

### 4.4 Data Transfer

After agent discovery and registration, a mobile host can communicate with a remote host.

```mermaid
graph LR
    RH["Remote host"] -- "1: sent to the home address" --> HA["Home agent"]
    HA -- "2: tunneled to the foreign agent" --> FA["Foreign agent"]
    FA -- "3: forwarded to the care-of address" --> MH["Mobile host"]
    MH -- "4: sent directly with the home address as source" --> RH
```

*Figure 14. Data transfer in Mobile IP*

1. **From remote host to home agent:** The remote host sends a packet with its own address as the source and the mobile host's home address as the destination, as though the mobile host were in its home network. The home agent intercepts this packet, pretending to be the mobile host by means of the proxy ARP technique of Chapter 19.
2. **From home agent to foreign agent:** The home agent sends the received packet to the foreign agent by tunneling. It encapsulates the whole IP packet inside another IP packet, with its own address as the source and the foreign agent's address as the destination.
3. **From foreign agent to mobile host:** The foreign agent receives the packet and removes the original packet. Since the destination address of the original packet is the mobile host's home address, the foreign agent consults a registry table to find the mobile host's care-of address and sends the packet to it. Otherwise, the packet would just be sent back to the home network.
4. **From mobile host to remote host:** The mobile host sends packets as it normally does, with its home address as the source and the remote host's address as the destination. Although the packet comes from the foreign network, it carries the mobile host's home address.

Throughout this process the remote host is unaware of any movement by the mobile host. It sends packets to the mobile host's home address and receives packets whose source is the mobile host's home address. The movement of the mobile host is thus completely transparent to the rest of the Internet.

### 4.5 Inefficiency in Mobile IP

Communication with Mobile IP can be inefficient. The severe case is called **double crossing (2X)**, and the moderate case **triangle routing (dog-leg routing)**.

```mermaid
graph TD
    subgraph a["(a) Double crossing"]
        subgraph FN1["Foreign network"]
            RH1["Remote host"]
            MH1["Mobile host"]
            FA1["Foreign agent"]
        end
        HA1["Home agent"]
        RH1 -- "1: across the Internet to home" --> HA1
        HA1 -- "2: back across the Internet" --> FA1
        FA1 --> MH1
    end
    subgraph b["(b) Triangle routing"]
        RH2["Remote host"] -- "1" --> HA2["Home agent"]
        HA2 -- "2" --> FA2["Foreign agent"] --> MH2["Mobile host"]
        RH2 -. "could-be path" .-> FA2
    end
```

*Figure 15. Double crossing and triangle routing in Mobile IP*

- **Double crossing:** It occurs when a remote host communicates with a mobile host that has moved to the same network (or site) as the remote host. When the mobile host sends a packet to the remote host, there is no inefficiency, since the communication is local. When the remote host sends a packet to the mobile host, however, the packet crosses the Internet twice. Since a computer usually communicates with other local computers (the principle of locality), the inefficiency of double crossing is significant.
- **Triangle routing:** It occurs when the remote host communicates with a mobile host that is not attached to the same network (or site) as the remote host. When the mobile host sends a packet to the remote host, there is no inefficiency. When the remote host sends a packet to the mobile host, however, the packet goes from the remote host to the home agent and then to the mobile host, traveling two sides of a triangle instead of one.

**Solution:** The remote host can **bind** the care-of address to the mobile host's home address. For example, when the home agent receives the first packet for a mobile host, it forwards the packet to the foreign agent and can also send an update binding packet to the remote host so that future packets are sent to the care-of address. The remote host keeps this information in a cache. The problem with this strategy is that the cache entry becomes outdated once the mobile host moves, and the home agent must then send a warning packet to inform the remote host of the change. This is the same idea as the direct routing of Section 3.2.

---

<br>

## 5. Managing Mobility in Cellular Networks

A cellular network implements the principles of Section 3 with components that have names different from those of Mobile IP. This section follows how a UE attaches to an LTE network and how it changes base stations, with the same addresses as the example of Section 1.4, looks briefly at how the same principles were applied to telephone calls in GSM, and then compares the three.

### 5.1 The LTE Attach Procedure

> **Definition:** **Attach** is the procedure by which a UE that has been switched on registers itself with the network and obtains a default bearer.

The UE of Section 1.4 is switched on in the cell of eNodeB A. Keeping only the steps of the attach procedure [3] that are involved in creating the tunnels gives the following.

1. The UE sends an attach request, and eNodeB A forwards it to the MME.
2. The MME authenticates the UE with authentication information obtained from the HSS and then asks the HSS to update the location. The HSS records the MME that serves this UE and returns the subscription information. If the UE is roaming in another operator's network, the MME of the visited network performs this exchange with the HSS in the UE's home network [3].
3. The MME selects an S-GW and a P-GW and asks the S-GW to create a session. The S-GW forwards the request to the P-GW, announcing TEID 0x2002, on which it will receive in the downlink S5 tunnel.
4. The P-GW allocates the IP address 10.20.0.7 for the UE and replies with TEID 0x3001, on which it will receive in the uplink S5 tunnel. The S-GW tells the MME TEID 0x2001, on which it will receive in the uplink S1 tunnel.
5. The MME sends the S-GW's address and TEID 0x2001 to eNodeB A together with the attach accept message. eNodeB A sets up a radio bearer with the UE and delivers the attach accept. The UE now knows its IP address and can send uplink data.
6. eNodeB A tells the MME TEID 0x5001, on which it will receive in the downlink S1 tunnel.
7. When the MME passes this value to the S-GW, the downlink path is also complete, giving the state of Figure 2.

In the terms of Section 3, the address allocated by the P-GW plays the role of a permanent address that does not change while the UE is attached, and the eNodeB address and TEID remembered by the S-GW play the role of a care-of address.

### 5.2 Idle UEs and Paging

A UE that is not exchanging data enters the idle state, in which it releases its radio connection to save power. In the connected state the MME knows the eNodeB serving the UE, but in the idle state it knows only the list of **tracking areas** it gave to the UE [3]. A tracking area is a zone that groups several cells, and an idle UE performs a tracking area update with the MME only when it enters a tracking area that is not in its list [3].

When a datagram arrives for an idle UE, the S-GW buffers it and notifies the MME [3], and the MME has the eNodeBs in the tracking areas of the list call the UE. This call is **paging**. When the UE answers and returns to the connected state, the S1 tunnel is created again and the buffered datagrams are delivered. A larger list means fewer updates by the UE but more cells to page, so the size of the list is chosen by weighing the two costs.

### 5.3 Handoff between Base Stations

> **Definition:** A **handoff** is the change of the base station to which a communicating UE is connected to another base station; the 3GPP specifications call it a handover.

A UE in the connected state moves from the cell of eNodeB A to the cell of eNodeB B (10.1.2.1). Consider the case in which the MME and the S-GW do not change and the two eNodeBs are connected over the X2 interface [2], [3].

```mermaid
sequenceDiagram
    participant UE as UE
    participant A as eNodeB A
    participant B as eNodeB B
    participant MME as MME
    participant SGW as S-GW
    UE->>A: 1: Measurement report
    A->>B: 2: Handoff request
    B->>A: 3: Handoff request acknowledgment
    A->>UE: 4: Handoff command
    A->>B: 4: Forwarding of downlink data
    UE->>B: 5: Synchronization, handoff complete
    B->>MME: 6: Path switch request
    MME->>SGW: 7: Modify bearer request (10.1.2.1, TEID 0x7003)
    SGW->>A: 8: End marker
    SGW->>MME: 9: Modify bearer response
    MME->>B: 9: Path switch request acknowledgment
    B->>A: 10: Resource release
```

*Figure 16. Handoff between eNodeBs over the X2 interface*

**Preparation (steps 1-3).** The core network is not involved, and the two eNodeBs exchange messages directly [2].

1. The UE measures the signals of the current cell and neighboring cells as configured by eNodeB A and reports them.
2. eNodeB A decides on a handoff from the measurement reports and the state of the radio resources, and sends a handoff request to eNodeB B.
3. eNodeB B reserves resources and returns an acknowledgment carrying the information the UE needs to enter the new cell.

**Execution (steps 4-5).** Data must not be lost while the UE changes cells.

4. eNodeB A sends a handoff command to the UE and hands over to eNodeB B the downlink datagrams that it has not yet delivered or that keep arriving from the S-GW. eNodeB B buffers them.
5. The UE detaches from the old cell, synchronizes to the new cell, and reports completion to eNodeB B. From this point the UE sends uplink data through eNodeB B.

**Completion (steps 6-10).** The downlink path in the core network is switched to the new base station [3].

6. eNodeB B sends the MME a path switch request, which informs it that the UE has changed cells. The request contains TEID 0x7003, on which eNodeB B will receive in the downlink S1 tunnel.
7. The MME tells the S-GW the address and TEID of eNodeB B in a modify bearer request.
8. The S-GW starts sending downlink datagrams to the new address and TEID and, immediately after switching the path, sends an **end marker** packet on the old path. The end marker is forwarded through eNodeB A to eNodeB B, and until it arrives eNodeB B sends the datagrams handed over by eNodeB A to the UE first, which preserves the order.
9. The S-GW replies to the MME, and the MME acknowledges the path switch to eNodeB B.
10. eNodeB B tells eNodeB A to release resources, and eNodeB A frees the resources it used for this UE.

| Item | Before the handoff | After the handoff |
|:-----|:-----|:-----|
| IP address of the UE | 10.20.0.7 | 10.20.0.7 |
| S5 tunnel (P-GW to S-GW) | Destination 10.2.0.1, TEID 0x2002 | Destination 10.2.0.1, TEID 0x2002 |
| Downlink S1 tunnel (S-GW to eNodeB) | Destination 10.1.1.1, TEID 0x5001 | Destination 10.1.2.1, TEID 0x7003 |

*Table 7. Addresses and tunnels before and after the handoff*

The only thing that changed in Table 7 is the endpoint of the downlink S1 tunnel remembered by the S-GW. The P-GW and the server on the Internet are unaware of the handoff, and because the UE's IP address stays the same, its TCP connections are kept. Like the anchor foreign agent of Section 3.2, the S-GW is the anchor that does not change during movement. In the 5GC, the UPF plays the same anchor role and sends end markers on the old path after switching the path [6].

> **Caution:** **Who decides the handoff.** The UE measures the signals, but the eNodeB to which the UE was connected decides and initiates the handoff [2].

### 5.4 Call Routing and the Anchor MSC in GSM

2G GSM applied the same principles to telephone calls. The home network has a **home location register (HLR)** that holds the subscriber's telephone number and location information, and a visited network has a **visitor location register (VLR)** that records the mobile users currently in its area. When a mobile phone enters a visited network, the VLR informs the user's HLR of the location.

When a correspondent dials the mobile user's telephone number, the call first goes to the gateway MSC of the home network (the home MSC). The home MSC queries the HLR to obtain the **mobile station roaming number (MSRN)**, or roaming number, and uses it to set up the second leg of the call to the MSC of the visited network. The roaming number is a temporary number used only while the user is in the visited network, and it is visible to neither the correspondent nor the mobile user. Since the call goes through the home network to the visited network, this is indirect routing.

When the mobile device crosses into an area served by a different MSC during a call, an **anchor MSC** is used. The anchor MSC is the visited MSC where the mobile device was when the call began, and however many inter-MSC handoffs occur afterward, the call passes through the home MSC, the anchor MSC, and the visited MSC of that moment in that order. There are therefore at most three MSCs between the correspondent and the mobile device.

### 5.5 Mobile IP, GSM, and LTE Compared

The three systems have elements with the same roles under different names, and all use indirect routing through a fixed point (the home agent, the home MSC, or the P-GW).

| Role | Mobile IP | GSM | LTE |
|:-----|:-----|:-----|:-----|
| Identifier that does not change | Permanent address | Telephone number | IP address allocated by the P-GW |
| Where the location is recorded | Home agent | HLR | HSS and MME |
| Entity that assists mobility at the visited place | Foreign agent | Visited MSC and VLR | MME and S-GW |
| Temporary value that indicates the location | Care-of address | Roaming number | eNodeB address and TEID |
| How traffic is handed on | IP tunnel starting at the home agent | Call leg set up from the home MSC to the visited MSC | GTP tunnel starting at the P-GW |
| Anchor that does not change during movement | Home agent | Anchor MSC | S-GW |

*Table 8. Correspondence of mobility management elements in Mobile IP, GSM, and LTE*

---

<br>

## 6. Impact of Wireless and Mobility on Higher Layers

Wireless networks differ significantly from wired ones at the link layer (because of wireless channel characteristics such as fading, multipath, and hidden terminals) and at the network layer (because of mobile users who change their points of attachment). Are there important differences at the transport and application layers as well? Since the network layer provides the same best-effort delivery service to upper layers in wired and wireless networks, the differences might seem minor. Indeed, TCP and UDP do operate in networks with wireless links. However, transport protocols, and TCP in particular, can perform very differently in wired and wireless networks, and it is in performance that the differences appear.

TCP retransmits segments that are lost or corrupted on the path between sender and receiver (Chapter 8). For mobile users, loss can result from network congestion (router buffer overflow) or from handoff (for example, delays in rerouting segments to a mobile's new point of attachment). In all cases, TCP's receiver-to-sender ACK indicates only that a segment was not received intact; it does not tell the sender whether the loss was due to congestion, occurred during handoff, or resulted from detected bit errors. The sender retransmits the segment in every case and, for congestion control, likewise decreases its congestion window (Chapter 9). By unconditionally decreasing its congestion window, TCP implicitly assumes that segment loss results from congestion rather than corruption or handoff.

As seen in Chapter 22, however, bit errors are much more common in wireless networks than in wired ones. When a loss is due to bit errors or handoff, router buffers may be empty and packets may be flowing along the end-to-end path unimpeded by congestion, so there is no reason for the TCP sender to decrease its congestion window and its sending rate. There are three broad classes of approaches to this problem.

| Approach | Content |
|:-----|:-----|
| Local recovery | Recovers from bit errors when and where they occur (for example, on the wireless link), as in the 802.11 ARQ of Chapter 22 or more sophisticated approaches that use both ARQ and FEC |
| TCP sender awareness of wireless links | In local recovery, the TCP sender is unaware that its segments cross a wireless link; instead, the TCP sender and receiver can be aware of the wireless link, distinguish congestive losses in the wired network from corruption or loss on the wireless link, and invoke congestion control only for congestive wired-network losses |
| Split connection | Breaks the end-to-end connection between the mobile user and the other end point into two transport-layer connections, one from the mobile host to the wireless access point and one from the access point to the other end point (a wired host); the wireless part can use a standard TCP connection or a specially tailored error recovery protocol over UDP; split TCP connections are widely used in cellular data networks and improve performance significantly |

*Table 9. Three approaches to the TCP problem in wireless settings*

At the application layer, an important consideration is that wireless links, especially cellular ones, often have relatively low bandwidth, so bandwidth must be treated as a scarce commodity. For example, a Web server serving content to a browser on a 4G phone may not be able to provide the same image-rich content it gives to a browser on a wired connection. On the other hand, the mobility that wireless links enable makes possible a rich set of location-aware and context-aware applications.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| In 4G LTE, voice is not carried in IP datagrams but over a separate circuit-switched network. | **F.** 4G is all-IP, so both voice and data are carried in IP datagrams. |
| In LTE, user data goes through the MME to the P-GW. | **F.** The MME handles only the control plane, and user data passes through the eNodeB, S-GW, and P-GW. |
| The TEID of a GTP tunnel is chosen by the node that sends the packets. | **F.** The receiving node chooses it and tells it to the sending node in a control-plane message. |
| A UE in the NSA option exchanges data through an NR base station, but its core network is the EPC. | **T.** Connecting the NR base station directly to the 5GC is the SA option. |
| With indirect routing, the correspondent must know the mobile node's care-of address. | **F.** The correspondent sends to the permanent address; only the home and foreign agents know the care-of address. |
| The home agent encapsulates the correspondent's original datagram in a new datagram addressed to the care-of address. | **T.** The foreign agent decapsulates it and delivers the original datagram to the mobile node. |
| Direct routing removes triangle routing but requires a mobile-user location protocol. | **T.** The correspondent agent must ask the home agent for the care-of address. |
| Mobile IP agent advertisement defines a new packet type. | **F.** It appends a mobility agent advertisement extension to the ICMP router advertisement message. |
| Mobile IP registration messages are sent over a TCP connection. | **F.** They are carried in UDP datagrams sent to port 434. |
| Double crossing occurs when the remote host and the mobile host are in the same network. | **T.** The remote host's packets cross the Internet twice through the home agent. |
| When a UE in LTE hands off to the cell of another eNodeB, its IP address changes. | **F.** What changes is the endpoint of the tunnel from the S-GW to the eNodeB; the address allocated by the P-GW stays the same. |
| An LTE handoff is decided by the UE that measured the signals. | **F.** The old eNodeB, which receives the UE's measurement reports, decides and initiates it. |
| TCP decreases its congestion window even for losses caused by bit errors on a wireless link. | **T.** TCP cannot distinguish the causes of loss and assumes congestion. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Cellular generations | Cellular technology evolved from 1G analog voice and 2G digital voice, through 3G with a data core beside the voice core, to 4G LTE with an all-IP core and 5G with a service-based core. |
| LTE architecture | It consists of eNodeBs and the EPC, an all-IP core, in which the S-GW and P-GW forward data and the MME and HSS handle control. |
| Bearers and GTP tunnels | A bearer is the concatenation of the radio, S1, and S5 segments, and the S1 and S5 segments are GTP tunnels distinguished by TEIDs chosen by the receiver. |
| 5G | It consists of the NR base station, the gNB, and the service-based core 5GC, which divides its functions into the AMF, SMF, and UPF. NSA connects an NR base station to the EPC, and SA connects the gNB directly to the 5GC. |
| Degrees of mobility | Mobility ranges from movement within one access network, through movement with disconnection, to movement keeping connections, and the need to keep the address depends on the application. |
| Home and foreign networks | A mobile node has a permanent address in its home network and a care-of address in the foreign network, and home and foreign agents manage its mobility. |
| Indirect routing | The correspondent sends to the permanent address, the home agent tunnels to the care-of address, and the foreign agent decapsulates and delivers; it suffers from triangle routing. |
| Direct routing | A correspondent agent learns the care-of address and tunnels directly, and forwarding during movement is handled with an anchor foreign agent. |
| Mobile IP | It consists of three phases: agent discovery (ICMP advertisement and solicitation), registration (request and reply on UDP port 434), and data transfer by indirect routing. |
| Inefficiency of Mobile IP | Double crossing occurs if the remote host is in the same network, triangle routing otherwise, and binding the care-of address at the remote host reduces it. |
| LTE attach and paging | In the attach procedure the HSS records the MME, the P-GW allocates the address, and the tunnels are created. An idle UE is tracked at the granularity of its tracking area list and found by paging. |
| LTE handoff | The old eNodeB decides, the two eNodeBs carry out preparation and execution directly, and in the completion phase only the endpoint of the S-GW's downlink S1 tunnel changes. |
| GSM call routing | The home MSC obtains the roaming number from the HLR and connects the call to the visited MSC by indirect routing, and inter-MSC handoffs go through the anchor MSC. |
| Impact on higher layers | TCP mistakes wireless losses for congestion and slows down, which is addressed by local recovery, wireless-aware TCP, and split connections. |

---

<br>

## Self-Check Questions

1. **Encapsulation in a GTP tunnel:** In the same network as the example of Section 1.4, the UE (10.20.0.7) sends a 1,200-byte datagram to the server 203.0.113.5. The TEID the S-GW chose for receiving in the uplink S1 tunnel is 0x2001. Give the source and destination addresses of the outer IP header, the TEID, and the total size of the packet that eNodeB A sends to the S-GW.

   <details>
   <summary>Answer</summary>

   The source of the outer IP header is the address of eNodeB A, 10.1.1.1, and the destination is the address of the S-GW, 10.2.0.1. The TEID is 0x2001, chosen by the receiving side, the S-GW. The size is the 1,200 bytes of the original datagram plus an 8-byte GTP header, an 8-byte UDP header, and a 20-byte outer IPv4 header, which is 1,236 bytes. The source 10.20.0.7 and destination 203.0.113.5 of the inner datagram do not change.

   </details>

2. **NSA and SA:** An operator added NR base stations to its LTE network and started 5G service in the NSA option. Name the base station that provides the control-plane connection to the core and the kind of core network in this option, and explain what must change to offer network slices.

   <details>
   <summary>Answer</summary>

   In the NSA option the UE is connected to an LTE eNodeB and an NR base station at the same time, the eNodeB provides the control-plane connection to the core, and the core network is the EPC. The NR base station only adds data transmission capacity. Network slices are a function of the 5GC, so the operator must deploy a 5GC consisting of the AMF, SMF, and UPF and move to the SA option, in which the gNB connects directly to the 5GC.

   </details>

3. **Path under indirect routing:** A correspondent sends a datagram to a mobile node in a foreign network (permanent address 128.119.40.186, care-of address 79.129.13.2). Give the path of the datagram until it reaches the mobile node and the destination address of the outermost IP header on each segment. What path does the mobile node's reply take?

   <details>
   <summary>Answer</summary>

   The correspondent sends with destination 128.119.40.186, the permanent address, so the datagram is routed to the home network and intercepted by the home agent. The home agent encapsulates the entire original datagram in a new datagram whose destination is the care-of address 79.129.13.2 and sends it to the foreign agent. The foreign agent decapsulates it and delivers the original datagram, with destination 128.119.40.186, to the mobile node. The mobile node's reply, with its permanent address as source and the correspondent's address as destination, goes directly to the correspondent without passing through the home agent.

   </details>

4. **LTE handoff:** The UE of Section 5.3 moves again, from eNodeB B to the cell of eNodeB C (10.1.3.1), and eNodeB C chose 0x9005 as the TEID of the downlink S1 tunnel. The MME and the S-GW do not change. (a) Give the outer destination address and TEID that the S-GW attaches to datagrams for the UE after the handoff. (b) What happens to the outer destination address and TEID that the P-GW attaches? (c) Explain why the TCP connection between the UE and the server is kept.

   <details>
   <summary>Answer</summary>

   (a) The outer destination address is the address of eNodeB C, 10.1.3.1, and the TEID is 0x9005, chosen by eNodeB C. (b) The values the P-GW attaches remain destination 10.2.0.1 and TEID 0x2002. Because the S-GW is the mobility anchor, the P-GW need not know about the handoff. (c) The UE's IP address 10.20.0.7 does not change, so the addresses and ports that identify the TCP connection stay the same. In the execution phase the old eNodeB hands downlink datagrams over to the new eNodeB and the end marker preserves their order, which also reduces loss and reordering during the handoff.

   </details>

5. **TCP and wireless loss:** Why does TCP performance suffer when segments are lost to bit errors on a wireless link? Explain how the split-connection approach reduces this problem.

   <details>
   <summary>Answer</summary>

   The TCP sender learns from ACKs only that a segment did not arrive and cannot distinguish the cause, so it treats every loss as congestion and decreases its congestion window. If the loss was caused by wireless bit errors, the sender slows down even though the network is not congested, and throughput drops needlessly. The split-connection approach breaks the end-to-end connection into a connection between the mobile host and the wireless access point and one between the access point and the wired host. Losses on the wireless part are handled by the wireless connection, so TCP on the wired part does not decrease its congestion window because of wireless losses.

   </details>

---

<br>

## References

1. A. Sultan, "5G System Overview," 3GPP, Aug. 2022. [Online]. Available: https://www.3gpp.org/technologies/5g-system-overview
2. 3GPP, "Evolved Universal Terrestrial Radio Access (E-UTRA) and Evolved Universal Terrestrial Radio Access Network (E-UTRAN); Overall description; Stage 2," TS 36.300, V19.2.0, Aug. 2026. [Online]. Available: https://www.etsi.org/deliver/etsi_ts/136300_136399/136300/19.02.00_60/ts_136300v190200p.pdf
3. 3GPP, "General Packet Radio Service (GPRS) enhancements for Evolved Universal Terrestrial Radio Access Network (E-UTRAN) access," TS 23.401, V19.6.0, Jul. 2026. [Online]. Available: https://www.etsi.org/deliver/etsi_ts/123400_123499/123401/19.06.00_60/ts_123401v190600p.pdf
4. 3GPP, "General Packet Radio System (GPRS) Tunnelling Protocol User Plane (GTPv1-U)," TS 29.281, V19.2.0, Jan. 2026. [Online]. Available: https://www.etsi.org/deliver/etsi_ts/129200_129299/129281/19.02.00_60/ts_129281v190200p.pdf
5. 3GPP, "NR; NR and NG-RAN Overall description; Stage-2," TS 38.300, V19.4.0, Sep. 2026. [Online]. Available: https://www.etsi.org/deliver/etsi_ts/138300_138399/138300/19.04.00_60/ts_138300v190400p.pdf
6. 3GPP, "System architecture for the 5G System (5GS)," TS 23.501, V19.9.0, Oct. 2026. [Online]. Available: https://www.etsi.org/deliver/etsi_ts/123500_123599/123501/19.09.00_60/ts_123501v190900p.pdf
7. 3GPP, "Evolved Universal Terrestrial Radio Access (E-UTRA) and NR; Multi-connectivity; Overall description; Stage-2," TS 37.340, V19.3.0, Aug. 2026. [Online]. Available: https://www.etsi.org/deliver/etsi_ts/137300_137399/137340/19.03.00_60/ts_137340v190300p.pdf
8. Z. Zhu, R. Wakikawa, and L. Zhang, "A Survey of Mobility Support in the Internet," RFC 6301, Jul. 2011. [Online]. Available: https://www.rfc-editor.org/rfc/rfc6301
