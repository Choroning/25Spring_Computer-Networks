# Chapter 28 — Data Center and AI Cluster Networks

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Define bisection bandwidth and the oversubscription ratio and compute them for a given data center configuration
> 2. Compute the numbers of switches, hosts, and paths in a k-ary fat-tree and explain how a Clos design raises the bandwidth between hosts
> 3. Explain how ECMP chooses a path by flow hashing and why large flows collide
> 4. Explain the causes of incast and compute the DCTCP update of α and the reduction of the congestion window
> 5. Explain how RDMA, RoCEv2, and PFC work and the problems that lossless Ethernet causes
> 6. Define the collective communication of AI training and compute the volume and time of ring AllReduce

---

## Table of Contents

- [1. Requirements of Data Center Networks](#1-requirements-of-data-center-networks)
  - [1.1 Limits of the Hierarchical Design and East-West Traffic](#11-limits-of-the-hierarchical-design-and-east-west-traffic)
  - [1.2 Bisection Bandwidth and Oversubscription](#12-bisection-bandwidth-and-oversubscription)
- [2. Clos Topologies and the Fat-Tree](#2-clos-topologies-and-the-fat-tree)
  - [2.1 Clos Networks](#21-clos-networks)
  - [2.2 Structure of the k-ary Fat-Tree](#22-structure-of-the-k-ary-fat-tree)
  - [2.3 Computing Scale and Path Counts](#23-computing-scale-and-path-counts)
- [3. ECMP and Multipath Routing](#3-ecmp-and-multipath-routing)
  - [3.1 Equal-Cost Multipath and Flow Hashing](#31-equal-cost-multipath-and-flow-hashing)
  - [3.2 Collisions of Large Flows](#32-collisions-of-large-flows)
  - [3.3 Ways to Reduce Collisions](#33-ways-to-reduce-collisions)
- [4. Congestion Control in Data Centers](#4-congestion-control-in-data-centers)
  - [4.1 Characteristics of Data Center Traffic](#41-characteristics-of-data-center-traffic)
  - [4.2 Incast](#42-incast)
  - [4.3 How DCTCP Works](#43-how-dctcp-works)
  - [4.4 DCTCP Calculations and Deployment Conditions](#44-dctcp-calculations-and-deployment-conditions)
- [5. RDMA and Lossless Ethernet](#5-rdma-and-lossless-ethernet)
  - [5.1 RDMA and Kernel Bypass](#51-rdma-and-kernel-bypass)
  - [5.2 InfiniBand and RoCEv2](#52-infiniband-and-rocev2)
  - [5.3 Priority-based Flow Control (PFC)](#53-priority-based-flow-control-pfc)
  - [5.4 Side Effects of PFC](#54-side-effects-of-pfc)
- [6. Communication in AI Training Clusters](#6-communication-in-ai-training-clusters)
  - [6.1 Distributed Training and Collective Communication](#61-distributed-training-and-collective-communication)
  - [6.2 Ring AllReduce](#62-ring-allreduce)
  - [6.3 Scale-Up and Scale-Out Networks](#63-scale-up-and-scale-out-networks)
  - [6.4 Designs Fitted to AI Training Traffic](#64-designs-fitted-to-ai-training-traffic)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Requirements of Data Center Networks

Section 7 of Chapter 21 covered the hierarchical data center network that stacks TOR switches, tier-2 switches, tier-1 switches, and access routers, along with its limits. This chapter starts from those limits and walks through how today's large data centers and AI training clusters have redesigned the topology, routing, congestion control, and transport.

### 1.1 Limits of the Hierarchical Design and East-West Traffic

Data center traffic splits into two kinds by direction [1].

> **Definition:** **North-south traffic** is traffic between servers inside the data center and users or other data centers outside it.

> **Definition:** **East-west traffic** is traffic that servers inside the same data center exchange with each other.

A single user request can trigger hundreds of backend requests inside the data center. East-west traffic is therefore several orders of magnitude larger than north-south traffic, and it keeps growing with workloads such as machine learning [1]. The load balancer of Section 7.2 of Chapter 21 is the entrance for north-south traffic, but most of the problems in this chapter arise in east-west traffic.

As Section 7.4 of Chapter 21 showed, in a hierarchical design one upper-tier link carries the traffic of many hosts below it, so the rate between hosts in different racks can fall far below the NIC rate. Making the upper-tier links faster reduces the bottleneck, but the top switch becomes expensive and scales poorly [1]. A data center dominated by east-west traffic needs high bandwidth between any two servers, so it needs a measure that puts this limit into numbers.

Today each server connects to the TOR switch of its rack, and the access link between a server and the TOR switch is typically around 100 Gbps [1].

### 1.2 Bisection Bandwidth and Oversubscription

> **Definition:** **Bisection bandwidth** is, over all ways to split the nodes of a network into two halves of equal size, the smallest total bandwidth of the links between the two halves. It equals the minimum total bandwidth of the links that must be cut to divide the network into two equal halves.

Bisection bandwidth shows how much can be sent between the two halves of the worst split [1]. When N hosts all attach with links of rate R, letting the N/2 hosts of one half send at full rate to the other half at the same time requires a bisection bandwidth of N/2 × R. A network that delivers this value for every split is said to have **full bisection bandwidth** [1].

> **Definition:** **Oversubscription** is the state in which the total bandwidth the hosts can offer at once exceeds the bandwidth the network can actually carry under the worst communication pattern; the ratio of the two is the oversubscription ratio.

An oversubscription ratio of 1:1 means every host can talk to any other host at the full NIC rate, and 5:1 means only 20% of the host bandwidth is available for some communication patterns [2]. The same situation is sometimes stated as the share a host receives. For example, if the bisection bandwidth is half of full bisection bandwidth, hosts can send at only 50% of their full rate, and the network is called 2x oversubscribed [1]. Oversubscription is introduced on purpose to lower the total cost of the design, and typical designs around 2008 were oversubscribed from 2.5:1 (400 Mbps on a 1 Gbps NIC) to 8:1 (125 Mbps) [2].

**Example.** A rack holds 40 servers, each connected to the TOR switch at 100 Gbps. The TOR switch has four 400 Gbps uplinks to the tier above.

1. If every server in the rack sends out of the rack at full rate, the demand is 40 × 100 = 4,000 Gbps.
2. The uplink capacity is 4 × 400 = 1,600 Gbps, so the oversubscription ratio of this TOR switch is 4,000 : 1,600 = 2.5 : 1.
3. If all servers send out of the rack at once, each server gets 1,600 / 40 = 40 Gbps, that is, 40% of the NIC rate. Servers in the same rack do not cross the uplinks, so they are not subject to this limit.

> **Key Point:** Oversubscription is a trade between cost and performance. Cutting the upper-tier capacity to a fraction of the demand below lowers the equipment cost, but when cross-rack traffic piles up, the rate drops by that ratio.

---

<br>

## 2. Clos Topologies and the Fat-Tree

### 2.1 Clos Networks

Connecting every rack to one giant switch gives full bisection bandwidth. That switch, however, needs one port per rack, that is, thousands of ports, so it is impractical to build and prohibitively expensive even if built, and the whole data center network stops working if it breaks [1].

> **Definition:** A **Clos network** is a network that connects cheap commodity switches with the same port count in several stages, with every link at the same rate, and gains high bisection bandwidth by providing many distinct paths between nodes.

Telephone switches in the 1950s faced the same situation, where many small switches were cheaper than one large switch, and in a 1953 paper Charles Clos designed a topology that gives high bandwidth to many end devices by interconnecting small switches appropriately [2]. This idea scales by adding more of the same switches instead of building bigger ones [1]. Data centers use a **folded Clos** network, which folds the sending stage and the receiving stage into one layer of racks; traffic travels from the source rack deeper into the network and then back out to reach the destination rack [1]. The fully connected topology of Section 7.5 of Chapter 21, in which each tier-1 switch connects to every tier-2 switch, follows this idea too.

### 2.2 Structure of the k-ary Fat-Tree

The **fat-tree** is a form of Clos topology that Al-Fares et al. proposed for data centers, built only from identical switches with k ports (k even) [2]. The construction rules are as follows [1], [2].

- **Pod:** The network consists of k pods, and each pod has k/2 edge switches in the lower layer and k/2 aggregation switches in the upper layer.
- **Edge switch:** Of its k ports, k/2 connect one each to k/2 hosts and the other k/2 connect one each to the k/2 aggregation switches of the same pod. It corresponds to the TOR switch of Chapter 21.
- **Aggregation switch:** k/2 ports connect to the edge switches of the same pod, and the other k/2 connect to core switches.
- **Core switch:** There are (k/2)² of them, and each core switch connects its k ports one each to the k pods.

Every edge switch and aggregation switch uses half its ports downward and half upward, so at every layer the capacity going up equals the capacity coming from below. The fat-tree therefore has full bisection bandwidth [1]. Since every switch is the same commodity part, the network is cheap to build [2].

```mermaid
graph TD
    C1["Core 1"]
    C2["Core 2"]
    C3["Core 3"]
    C4["Core 4"]
    subgraph P1["Pod 1"]
        A11["Agg 1"]
        A12["Agg 2"]
        E11["Edge 1"]
        E12["Edge 2"]
        H11["2 hosts"]
        H12["2 hosts"]
    end
    subgraph P2["Pod 2"]
        A21["Agg 1"]
        A22["Agg 2"]
        E21["Edge 1"]
        E22["Edge 2"]
        H21["2 hosts"]
        H22["2 hosts"]
    end
    subgraph P3["Pod 3"]
        A31["Agg 1"]
        A32["Agg 2"]
        E31["Edge 1"]
        E32["Edge 2"]
        H31["2 hosts"]
        H32["2 hosts"]
    end
    subgraph P4["Pod 4"]
        A41["Agg 1"]
        A42["Agg 2"]
        E41["Edge 1"]
        E42["Edge 2"]
        H41["2 hosts"]
        H42["2 hosts"]
    end
    C1 --- A11 & A21 & A31 & A41
    C2 --- A11 & A21 & A31 & A41
    C3 --- A12 & A22 & A32 & A42
    C4 --- A12 & A22 & A32 & A42
    A11 --- E11 & E12
    A12 --- E11 & E12
    A21 --- E21 & E22
    A22 --- E21 & E22
    A31 --- E31 & E32
    A32 --- E31 & E32
    A41 --- E41 & E42
    A42 --- E41 & E42
    E11 --- H11
    E12 --- H12
    E21 --- H21
    E22 --- H22
    E31 --- H31
    E32 --- H32
    E41 --- H41
    E42 --- H42
```

*Figure 1. A fat-tree built from 4-port switches (k = 4)*

In Figure 1, Agg 1 of each pod connects to Cores 1 and 2, and Agg 2 connects to Cores 3 and 4. When a host in Pod 1 sends to a host in Pod 3, the way up chooses one of two aggregation switches at the edge switch and then one of two core switches at that aggregation switch, giving 2 × 2 = 4 choices. The way down from a core switch to the destination pod is fixed, one per core switch. A host under a different edge switch of the same pod is reached through one aggregation switch, in 2 ways, and hosts under the same edge switch go through that switch only.

### 2.3 Computing Scale and Path Counts

| Component | Count | k = 4 | k = 48 |
|:-----|:-----|:-----|:-----|
| Pods | k | 4 | 48 |
| Edge switches | k²/2 | 8 | 1,152 |
| Aggregation switches | k²/2 | 8 | 1,152 |
| Core switches | k²/4 | 4 | 576 |
| All switches | 5k²/4 | 20 | 2,880 |
| Hosts | k³/4 | 16 | 27,648 |
| Shortest paths between two hosts in different pods | (k/2)² | 4 | 576 |

*Table 1. Component counts of a k-ary fat-tree*

The formulas in Table 1 follow directly from the construction rules.

1. **Hosts:** Each of the k pods has k/2 edge switches, and each edge switch has k/2 hosts, so there are k × (k/2) × (k/2) = k³/4 hosts [1].
2. **Core switches:** Each of the k²/2 aggregation switches sends k/2 links up, so k³/4 links go up to the core layer. A core switch uses all k ports downward, so k³/4 ÷ k = k²/4 core switches are needed [1].
3. **Paths:** A shortest path to another pod picks one aggregation switch (k/2 choices) and one core switch (k/2 choices) on the way up, so there are (k/2)² of them.

Al-Fares et al. computed that a fat-tree of 48-port Gigabit Ethernet switches supports 1,152 subnets of 24 hosts each, that is, 27,648 hosts, with 576 equal-cost paths between two hosts in different pods [2]. At 2008 prices this network cost $8.64M, far less than the $37M of a traditional hierarchy of the same size [2].

> **Caution:** Full bisection bandwidth means that a path assignment using all the bandwidth exists, not that every routing scheme achieves it. A fat-tree has a set of paths that uses all host bandwidth for any communication pattern, but reaching 1:1 in practice can be hard while keeping the packets of a TCP flow in order [2]. How paths are chosen is the subject of Section 3.

---

<br>

## 3. ECMP and Multipath Routing

### 3.1 Equal-Cost Multipath and Flow Hashing

A Clos network has many paths, but ordinary routing protocols choose only one shortest path per source and destination pair, so some links get overloaded while others sit idle [3].

> **Definition:** **ECMP (equal-cost multipath)** is a forwarding scheme in which a router keeps all shortest paths of equal cost to a destination and splits traffic by choosing the next hop of one of them for each packet.

A small change to the routing algorithms of Chapter 14 yields all equal-cost paths. Link-state routing computes all equal-cost shortest paths for each destination rather than one, and distance-vector routing stores every neighbor that advertises the same minimum cost. One forwarding table entry then holds several next hops [3].

Alternating next hops packet by packet scatters the packets of one connection over paths with different delays, so they arrive out of order [3]. As Section 9.4 of Chapter 8 showed, a TCP sender treats three duplicate ACKs as a sign of loss and performs fast retransmit, and it also enters the fast recovery of Section 7.1 of Chapter 9 and shrinks the congestion window. To keep segments that are merely reordered from causing this, ECMP usually chooses the path per flow [3].

> **Definition:** **Flow hashing** chooses the next hop by hashing the header fields that identify a flow, namely the 5-tuple of source IP address, destination IP address, protocol, source port number, and destination port number. Packets of the same flow have the same hash value, so they always take the same path.

The **hash-threshold** method analyzed in RFC 2992 divides the key space produced by the hash into N regions of equal size, one per next hop, and uses the next hop that matches the region the packet's key falls into [4]. The region number is the quotient of the key divided by the region size, so a single array lookup finds it [4].

**Example.** With a 16-bit key (0-65,535) and 4 next hops, the region size is 65,536 / 4 = 16,384. If a flow's key is 40,000, the quotient of 40,000 ÷ 16,384 is 2, so the flow goes to region 2 counting from 0, that is, the third next hop. Every packet of this flow has the same key, so it goes to the same next hop as long as the region boundaries do not change [4].

When a next hop is removed or added, all region boundaries move and some flows change path. RFC 2992 analyzes that the fraction of flows that change path in the hash-threshold method lies between about 1/4 and 1/2, which is less than the (N - 1)/N of the modulo-N method, which picks by the remainder of the key divided by N [4].

### 3.2 Collisions of Large Flows

Flow hashing spreads the number of flows evenly over the links but does not look at flow sizes [3]. ECMP splits load statically without regard to flow bandwidth, so even simple communication patterns can oversubscribe particular links [2].

**Example.** An edge switch has 4 uplinks of 100 Gbps each, and 4 large flows each want to send at 100 Gbps. Assume the hash picks an uplink for each flow independently and uniformly.

1. The probability that all four flows pick different uplinks is 4!/4⁴ = 24/256 ≈ 0.094. More than nine times in ten, at least two flows share an uplink.
2. The probability that a given uplink is chosen by no flow is (3/4)⁴, so the expected number of empty uplinks is 4 × (3/4)⁴ ≈ 1.27.
3. An uplink carrying at least one flow is full, so the expected throughput of the four flows together is (4 - 1.27) × 100 ≈ 273 Gbps, about 68% of the ideal 400 Gbps.

In general, when m flows are spread uniformly over n paths, the probability of no collision is $`n!/((n-m)!\,n^m)`$ and the expected number of empty paths is $`n(1 - 1/n)^m`$. With many small flows the load on each link evens out, but with few large flows one collision cuts the total throughput sharply.

AI training traffic is exactly the latter case. Meta reported that the flows of AI training jobs are fewer and less diverse (lower in entropy) than traditional data center traffic and repeat their patterns, so ECMP hashing on the 5-tuple performed poorly [5]. Even in a simulation of 1,000 flows on 16 links, the flow count of the busiest link exceeded the per-link mean by more than 1.2 times, and real jobs were much worse [5].

### 3.3 Ways to Reduce Collisions

- **Raising entropy:** Split one flow into several flows to diversify the hash input. Meta had the collective library post messages round robin over several queue pairs (Section 5.1) and had the switches also hash the destination queue pair number of RoCE packets, which improved AllReduce performance by up to 40% [5].
- **Adding capacity:** As a short-term fix, Meta doubled the uplink capacity of rack switches relative to their downlinks, an expensive method that needs twice the network capacity [5].
- **Path pinning and central assignment:** Fix paths in advance by destination, or let a central controller that knows the job scheduler and the topology assign paths to flows. The path pinning Meta used first worked well only when whole racks were assigned to one job and there were no failures, and Meta later also introduced centralized traffic engineering [5].
- **Packet spraying:** Use a different path for each packet and make the receiver tolerate reordering. Ultra Ethernet redefines a header field such as the UDP source port as an entropy value, so the sender can change this value per packet to change the path [6].

---

<br>

## 4. Congestion Control in Data Centers

### 4.1 Characteristics of Data Center Traffic

All servers are in one building, so propagation delay is small, and queuing delay is often the largest source of delay [7]. The RTT measured without queuing was about 100 µs within a rack and under 250 µs between racks [8].

> **Definition:** A **mouse flow** is a small, latency-sensitive flow such as a search query and its result.

> **Definition:** An **elephant flow** is a large, throughput-sensitive flow such as a backup between servers.

A month-long measurement of more than 150 TB of traffic in a Microsoft cluster of about 6,000 servers found that 99.91% of the traffic was TCP. It mixed query traffic of 2-20 KB, latency-sensitive short messages of 100 KB-1 MB, and throughput-sensitive long flows of 1-100 MB [8].

> **Definition:** **Partition/aggregate** is a work pattern of applications in which an upper-tier aggregator splits a request, hands the pieces to lower-tier workers, and builds the result by collecting the workers' responses.

Web search, social network content composition, and advertisement selection use this pattern. Each task has a latency target of about 10-100 ms, and tasks that do not finish before their deadline are cancelled, which lowers the quality of the result [8].

The loss-based TCP of Chapter 9 fills queues until packets are dropped, so when long flows fill a queue, short flows through the same queue wait behind them [7]. In the Microsoft measurement, 10% of response packets saw 1-14 ms of queuing delay because of long flows sharing the queue [8].

### 4.2 Incast

> **Definition:** **Incast** is the phenomenon in which many senders send toward the same switch port within a short time, overflow the buffer available to that port, and have packets dropped. It occurs even when each flow is small.

In the partition/aggregate pattern the aggregator's request synchronizes the workers' responses, so the responses pile into the switch port of the aggregator almost at once [8]. Commodity data center switches have shallow buffers. The TOR switches of the measured cluster shared 4 MB of buffer among 48 ports of 1 Gbps and 2 ports of 10 Gbps [8]. If one request goes to all servers in the rack and each server responds with 2 KB, the responses total more than 86 KB [8].

Incast is especially harmful because the responses are small. The responses of the measured application were 2 KB, that is, two packets [8]. Fast retransmit in Section 9.4 of Chapter 8 needs three duplicate ACKs, but when only two packets are sent, losing one leaves almost no following packets, so no duplicate ACKs arise. The loss is then recovered only after the retransmission timer of Section 10 of Chapter 8 expires, and in this measurement the minimum RTO (RTOmin) was 300 ms [8].

**Example.** In a data center with an RTT of 250 µs and an RTOmin of 300 ms, one timeout equals 300 ms / 250 µs = 1,200 RTTs. Since the latency target of a task is 10-100 ms, a response that suffers one timeout almost always misses the deadline and is left out of the result [8].

Application developers limited the response size to 2 KB to improve the odds that responses fit in switch memory, and they delayed responses at random by about 10 ms on average to desynchronize them. Jittering avoids timeouts and lowers the high-percentile response time, but the deliberately added delay raises the median [8]. Reducing RTOmin also lessens the impact of timeouts, but it does not solve the delay caused by queue buildup [8].

### 4.3 How DCTCP Works

> **Definition:** **DCTCP (Data Center TCP)** is a TCP congestion control for data centers that estimates the extent of congestion from the fraction of packets that switches marked with ECN and reduces the congestion window in proportion to that extent.

DCTCP, which Section 10.2 of Chapter 9 mentions as one of the protocols that use ECN, was published in 2010 by researchers from Microsoft and Stanford [8]. The ECN of Section 10.1 of Chapter 9 signals only whether congestion exists, in one bit, but DCTCP gathers the fraction of marked packets and gives the sender information worth several bits [8]. It works in three parts.

1. **Marking at the switch:** When a packet arrives and the queue length exceeds a threshold K, the switch sets the CE (Congestion Experienced) mark in the packet's IP header [9]. Because it uses the instantaneous queue length rather than the average, the sender learns as soon as the queue exceeds K. Setting both thresholds of the RED marking feature of many switches to K produces this behavior [8].
2. **ECE at the receiver:** The standard ECN receiver of Section 10.1 of Chapter 9 sets ECE on a series of ACKs until the sender confirms with CWR, so the sender cannot tell which packets were marked [8]. A DCTCP receiver conveys this exactly. The receiver keeps as state whether the last packet it received carried CE, sets the ECE bit of its ACKs equal to that state, and when the state changes it sends an ACK at once without waiting for delayed ACK [9]. The sender knows how many packets each ACK covers, so it can reconstruct the exact runs of marked packets [8].
3. **Control at the sender:** For each observation window of about one window, that is, about one RTT, the sender computes the fraction M of the sent bytes that were marked, and it updates its estimate α of the extent of congestion as follows [9].

```math
\alpha \leftarrow (1 - g)\,\alpha + g \cdot M
```

g is an estimation gain between 0 and 1 whose value the implementation chooses, and some implementations use 1/16 [9]. The experiments of the DCTCP paper also used g = 1/16 [8]. Instead of always halving the congestion window on a mark, the sender reduces it as follows [9].

```math
\text{cwnd} \leftarrow \text{cwnd} \times \left(1 - \alpha/2\right)
```

α becomes an estimate of the probability that the queue length exceeds K [8]. When α is near 0, the window barely shrinks, and when α is 1, it halves as in the AIMD of Section 8.1 of Chapter 9. The way the window grows without loss is the same as in TCP.

> **Key Point:** TCP reacts only to the fact that congestion exists and halves its window, whereas DCTCP measures the extent of congestion by the marking fraction and reduces only that much. It therefore keeps the queue small, near K, while still using the link fully.

On 1 Gbps and 10 Gbps commodity switches, DCTCP delivered the same or better throughput than TCP while using 90% less buffer, a tenfold increase in background traffic did not affect foreground traffic, and a tenfold increase in foreground traffic caused no timeouts, which largely eliminated the incast problem [8].

### 4.4 DCTCP Calculations and Deployment Conditions

**Example 1.** A sender with g = 1/16 and current α = 0.2 learns that 40% of the bytes it sent in the last window were marked (M = 0.4). Its congestion window is 100 packets.

1. The new estimate is α = (15/16) × 0.2 + (1/16) × 0.4 = 0.1875 + 0.025 = 0.2125.
2. The new congestion window is 100 × (1 - 0.2125/2) = 100 × 0.89375 ≈ 89.4 packets.
3. In the same situation, TCP with ECN cuts the congestion window to 50 packets.

**Example 2.** A sender starting from α = 0 sees persistent congestion in which every packet of every window is marked (M = 1). With g = 1/16, the estimate after the n-th window is $`\alpha_n = 1 - (15/16)^n`$.

| Window | α | Window reduction factor 1 - α/2 |
|:-----|:-----|:-----|
| 1 | 0.0625 | 0.9688 |
| 2 | 0.1211 | 0.9395 |
| 3 | 0.1760 | 0.9120 |
| 4 | 0.2275 | 0.8862 |

*Table 2. DCTCP α and window reduction factor under persistent congestion (g = 1/16)*

As Table 2 shows, each new observation enters with a weight of only 1/16, so congestion that lasts only one or two RTTs shrinks the window only a little. If congestion persists, α approaches 1 and the reduction factor approaches TCP's 1/2.

**Threshold K.** With the link rate expressed as C packets per second, RFC 8257 suggests K > (RTT × C)/7 [9]. On a 10 Gbps link with 1,500-byte packets, C = 10¹⁰ / (1,500 × 8) ≈ 833,333 packets/s, and with an RTT of 100 µs, RTT × C ≈ 83.3 packets, so K must exceed about 11.9. The experiments of the DCTCP paper used K = 20 packets on 1 Gbps ports and K = 65 packets on 10 Gbps ports [8].

**Deployment conditions.** In a data center the operator controls all the switches, so it can make all of them mark ECN in a consistent way. In the Internet, where not all routers support ECN, the ECN bit is not as effective [7]. RFC 8257 restricts DCTCP to data centers where the end hosts and the switching fabric are under a single administrative domain, and states that it MUST NOT be deployed over the public Internet without additional measures [9].

> **Note:** **pFabric.** Another approach changes switch scheduling instead of tuning the congestion window. pFabric carries the remaining flow size as each packet's priority; the switch sends the packet with the smallest remaining size first and drops the lowest-priority packet when the buffer is full. Senders send at full rate unless loss is severe. Flow completion times come very close to ideal, but both the switches and the hosts' TCP implementations must change [7].

---

<br>

## 5. RDMA and Lossless Ethernet

### 5.1 RDMA and Kernel Bypass

In ordinary socket communication, the operating system kernel receives the data an application sends, processes it in the TCP/IP stack, and hands it to the NIC. Copying data between user space and kernel space is expensive, and since the CPU must process every packet, fewer resources are left for the application [10].

> **[Operating Systems]** The operating system prevents application programs from accessing devices and kernel memory directly and lets them use kernel functions only through system calls. Data sent through a socket passes a system call and is copied from a user-space buffer to a kernel-space buffer before going to the device. When the context switches and copies across this boundary pile up per packet, the CPU becomes the bottleneck on fast links.

> **Definition:** **RDMA (remote direct memory access)** is a technology that lets one server access the memory of another server directly, without going through the other server's operating system or CPU.

RDMA implements transport functions such as reliable delivery and congestion control in NIC hardware, replacing the TCP/IP software stack [10]. Microsoft reported that for communication inside the data center, RDMA can replace TCP and achieve low latency, low CPU overhead, and high throughput [11].

> **Definition:** A **queue pair (QP)** is the basic abstraction of RDMA, a pair of a send work queue and a receive work queue. The application places work requests in the queues, the NIC processes them, and when processing finishes the NIC places a completion entry in the completion queue.

A queue pair configured to be reliable and in order is the closest to a TCP connection [10]. In a send operation, for example, both servers post work requests to their queues in advance, the two NICs move the data, and the CPUs are involved only in setup and in checking completion [10]. There is a price. RDMA needs specialized hardware and software, works best when the servers are physically close, and is more complex than the ordinary network stack [10].

### 5.2 InfiniBand and RoCEv2

RDMA has been widely used in high-performance computing on top of InfiniBand [11]. InfiniBand puts functions such as reliability in the network itself, that is, also in the switches [10]. Since data centers are already built on Ethernet and IP, **RoCE (RDMA over Converged Ethernet)**, which carries the InfiniBand transport layer over Ethernet, was created [12].

| Scheme | Encapsulation | Crossing routers |
|:-----|:-----|:-----|
| RoCEv1 | Puts InfiniBand transport packets directly into Ethernet frames with the dedicated Ethertype 0x8915 | Not routable |
| RoCEv2 | Puts transport packets inside a UDP header (destination port 4791) and an IP header | Can cross IP routers |

*Table 3. Comparison of RoCEv1 and RoCEv2*

Table 3 is based on the NVIDIA RoCE documentation and Meta's report [5], [12]. In RoCEv2 the UDP header is a stateless encapsulation layer that wraps the RDMA transport packet over IP. The destination port is a fixed value that marks RoCEv2, and the source port carries a value that distinguishes flows, so network equipment can apply optimizations such as ECMP without knowing the header format [12]. The 5-tuple hashing of Section 3.1 therefore works for RoCEv2 as is: traffic of the same queue pair follows the same path, while traffic of different queue pairs can follow different paths even between the same two servers [11]. This is why splitting over queue pairs in Section 3.3 raises entropy.

### 5.3 Priority-based Flow Control (PFC)

Unlike TCP, RDMA over RoCE requires a lossless network in which packets are never lost to switch buffer overflow [11]. RoCE adopted the InfiniBand transport protocol nearly as is and assumes lossless and strictly in-order delivery [6]. Meta recovered the rare losses with Go-Back-N retransmission [5], and the Go-Back-N of Chapter 7 resends every packet after a single lost one, so each loss is costly.

> **Definition:** **PFC (priority-based flow control)** is the IEEE 802.1Qbb flow control that prevents frame loss from congestion on full-duplex Ethernet links by stopping and restarting transmission separately for each traffic class (priority).

IEEE 802.1Qbb was approved in 2011 and applies the 802.3x PAUSE, which stops a whole link, separately to each priority [13]. Traffic classes are identified by the VLAN tag priority values [13], and the 3-bit priority field of the 802.1Q tag in Chapter 20 holds this value. Microsoft and Meta used a scheme that sets the priority by the DSCP value of the IP header instead of the VLAN tag [5], [11]. It works as follows [11].

1. The sending egress port keeps packets in up to eight queues, one per priority.
2. When the queue length of a priority at the receiving ingress port reaches the XOFF threshold, it sends a PFC pause frame to the upstream egress queue of that priority. The frame carries the priority to stop and the duration of the pause.
3. The upstream egress queue stops sending that priority when it receives the pause frame.
4. When the queue length falls below the XON threshold, the receiving side sends a pause frame with a duration of 0 to let transmission resume.

The upstream keeps sending until the pause frame reaches it and takes effect, so the ingress port must reserve **headroom** per priority to hold the packets that arrive in the meantime. The headroom size is determined by the MTU, the PFC reaction time of the egress port, and above all the propagation delay between the two devices [11].

**Example.** The fiber between two switches is 300 m long, signals propagate at 2 × 10⁸ m/s, and the link rate is 100 Gbps. In a simplified model that ignores reaction time and the MTU, a pause frame takes 300 / (2 × 10⁸) = 1.5 µs to reach the upstream, and the bits the upstream sent just before that take another 1.5 µs to arrive. So at least 3 µs of data, that is, 100 × 10⁹ × 3 × 10⁻⁶ = 300,000 bits = 37.5 KB, enters the queue additionally. Real headroom is larger because of frames already being transmitted and the reaction time. In Microsoft's network distances reached up to 300 m and the TOR and leaf switches had shallow buffers of 9 MB or 12 MB, so although the switches supported eight classes, there was headroom for only two lossless classes [11].

### 5.4 Side Effects of PFC

PFC prevents loss at the cost of the following side effects.

- **HOL blocking and congestion spreading:** PFC works hop by hop, so when congestion persists, pauses spread from the congestion point toward the sources. Flows heading to destinations unrelated to the congestion point then stop in the same queue too, causing unfairness and victim flows [11]. Meta also reported that HOL blocking from PFC spreading under persistent congestion causes flow unfairness and degraded performance [5].
- **Deadlock:** If the pauses of several switches form a cycle, no switch can drain its buffer. Microsoft actually hit a deadlock in which a loop of pauses formed among four switches because Ethernet switches flood packets with an unknown destination MAC address to all ports (switch self-learning in Chapter 20), and the deadlock did not go away even after restarting all the servers [11].
- **Pause frame storm:** If a single malfunctioning NIC keeps sending pause frames, the TOR, leaf, and spine switches stop one after another, so one NIC can block the entire network from transmitting [11].

> **[Operating Systems]** A deadlock occurs when several parties each wait for a resource that another holds, forming a circular wait. In PFC the buffers of switch ports are the resources, and an upstream waiting after a pause frame is the wait. When the dependencies among buffers form a cycle, a PFC deadlock results.

To reduce these side effects, RoCE networks also use per-flow congestion control. In the representative DCQCN, a congested switch marks packets with ECN, the receiving NIC returns a congestion notification packet (CNP), and the sending NIC lowers the rate of that flow [5]. DCQCN keeps queues short and lowers the chance that PFC is triggered and spreads, but PFC remains the last defense against loss [11]. Meta found DCQCN's parameters hard to tune for collective traffic, did not use DCQCN in its 400 Gbps network, and handled congestion with PFC and the receiver-driven scheme of Section 6.4 [5].

---

<br>

## 6. Communication in AI Training Clusters

### 6.1 Distributed Training and Collective Communication

Training a large model does not fit on one GPU, so the data or the model is split across many GPUs [5]. Training proceeds in iterations, and each iteration computes the loss by the forward pass, computes the gradients by the backward pass, and updates the parameters in the optimizer step. The participating GPUs must synchronize the gradients or the updated parameters several times per iteration, so they must exchange large amounts of data within a few milliseconds [5].

> **[Deep Learning]** In data-parallel training, each GPU holds a copy of the same model and computes gradients on a different minibatch. For all copies to keep the same parameters, the gradients of all GPUs must be summed or averaged to the same value before the update. Gradient size is proportional to the model's parameter count, so the larger the model, the more data is exchanged per iteration.

> **Definition:** **Collective communication** is a communication operation in which several nodes take part together to redistribute or combine data in a defined way.

When there are p nodes and each starts with a vector of p elements, the results of the main collective operations are as in Table 4 [14].

| Operation | What the nodes hold after the operation |
|:-----|:-----|
| Broadcast | The root's whole vector is copied to every node |
| Scatter | The i-th element of the root's vector goes to node i |
| Gather | The elements of every node's vector are collected into one vector at the root |
| AllGather | The i-th element held by node i becomes the i-th element of every node's output |
| Reduce | The elementwise sum of all vectors goes to the root |
| AllReduce | The elementwise sum of all vectors goes to every node |
| ReduceScatter | The elementwise sum is computed and its i-th element goes to node i |

*Table 4. Main collective operations (p nodes, vectors of p elements)*

AllReduce can be expressed as ReduceScatter followed by AllGather [14]. There is also AlltoAll, in which every node sends a different piece to every other node, creating a full-mesh pattern with traffic between every pair of nodes [5].

The parallelism scheme determines which collective is used. Data-parallel training (DDP) uses AllReduce, FSDP, which spreads the model state across GPUs, uses AllGather and ReduceScatter, and model parallelism that splits the embeddings of recommendation models uses AlltoAllv [5]. Because several parallelism schemes are combined, even a job using tens of thousands of GPUs keeps its largest collective at the scale of hundreds of GPUs [5].

### 6.2 Ring AllReduce

There are several ways to implement AllReduce. If every node sends its whole vector to every other node, it finishes in one step but each node must send D(p - 1) bytes; collecting and summing at one node and sending the result back cuts the total volume to 2D(p - 1) bytes, but that node becomes the bottleneck and a single point of failure. A tree takes O(log p) steps and a ring takes O(p) steps, but each step moves less data [15]. Here D is the size of the vector in bytes.

> **Definition:** **Ring AllReduce** is an AllReduce implementation that connects the nodes in a logical ring, splits the vector into as many chunks as there are nodes, and has each node send one chunk at a time to its right neighbor in a ReduceScatter phase and an AllGather phase.

When N nodes each hold a vector of size S, ring AllReduce proceeds as follows.

1. **ReduceScatter phase (N - 1 steps):** Split the vector into N chunks of size S/N. In each step every node sends one chunk to its right neighbor at the same time, and the receiver adds that chunk to its own copy of the same chunk. After N - 1 steps each node holds the full sum of a different chunk.
2. **AllGather phase (N - 1 steps):** Each node passes the chunk holding the full sum along the ring again, and after N - 1 steps every node holds the full sum of every chunk.

```mermaid
graph LR
    N0["Node 0"] --> N1["Node 1"]
    N1 --> N2["Node 2"]
    N2 --> N3["Node 3"]
    N3 --> N0
```

*Figure 2. The logical ring of a ring AllReduce with four nodes*

With four nodes and chunks 0-3, the chunk each node sends in each step is shown in Table 5. In step s (counting from 0) of ReduceScatter, node i sends chunk (i - s) mod 4, and when ReduceScatter ends, node i holds the full sum of chunk (i + 1) mod 4.

| Step | Node 0 → 1 | Node 1 → 2 | Node 2 → 3 | Node 3 → 0 |
|:-----|:-----|:-----|:-----|:-----|
| ReduceScatter 1 | Chunk 0 | Chunk 1 | Chunk 2 | Chunk 3 |
| ReduceScatter 2 | Chunk 3 | Chunk 0 | Chunk 1 | Chunk 2 |
| ReduceScatter 3 | Chunk 2 | Chunk 3 | Chunk 0 | Chunk 1 |
| AllGather 1 | Chunk 1 | Chunk 2 | Chunk 3 | Chunk 0 |
| AllGather 2 | Chunk 0 | Chunk 1 | Chunk 2 | Chunk 3 |
| AllGather 3 | Chunk 3 | Chunk 0 | Chunk 1 | Chunk 2 |

*Table 5. Chunks sent in each step of a four-node ring AllReduce*

For example, chunk 1 starts at node 1, is added at nodes 2 and 3 in turn, and arrives at node 0 in ReduceScatter 3, so node 0 holds the full sum of chunk 1. In AllGather 1, node 0 sends this chunk to node 1.

Each node sends 2(N - 1) times over the two phases, S/N at a time, so the volume one node sends is as follows.

```math
V = 2(N - 1) \cdot \frac{S}{N} = \frac{2(N - 1)}{N} S
```

Assuming all nodes send at bandwidth B at the same time and each step costs a fixed latency a, the time taken is roughly as follows.

```math
T \approx \frac{2(N - 1)}{N} \cdot \frac{S}{B} + 2(N - 1)\,a
```

The NCCL performance tests report the measured AllReduce bandwidth multiplied by the same factor 2(N - 1)/N as the bus bandwidth, so it can be compared with the hardware peak rate regardless of the number of nodes [16].

**Example.** The gradients are S = 1 GB, and each GPU can send at 400 Gbps, that is, B = 50 GB/s. Assume a latency of a = 10 µs per step.

1. With N = 8, each node sends 2 × 7 / 8 × 1 = 1.75 GB, so the bandwidth term is 1.75 / 50 = 35 ms and the latency term is 14 × 10 µs = 0.14 ms.
2. With N = 64, each node sends 2 × 63 / 64 × 1 ≈ 1.97 GB, so the bandwidth term is about 39.4 ms and the latency term is 126 × 10 µs = 1.26 ms.
3. Doing the same work by collecting at one node, that node alone receives 7 × 1 = 7 GB when N = 8, so receiving alone takes 7 / 50 = 140 ms.

> **Key Point:** In ring AllReduce one node sends 2(N - 1)/N × S, which never exceeds 2S however large N grows. The bandwidth term barely depends on the number of nodes, but the latency term, proportional to the number of steps, grows with N, so other implementations such as trees can win when messages are small or N is large.

The ring is a logical structure, so two nodes adjacent in the ring can actually be several hops apart. Link speeds differ greatly, as between two GPUs in the same server and two GPUs in different racks, so nodes adjacent in the ring should be physically close, and because AI jobs are predictable, jobs can be placed so that collectives run between nearby nodes [15].

The code below simulates ring AllReduce on four nodes and checks that every node ends with the elementwise sum and how many chunks each node sent.

```python
def ring_allreduce(vecs):
    n = len(vecs)                # number of nodes in the ring
    data = [v[:] for v in vecs]  # each node's working copy
    sent = [0] * n               # chunks sent by each node
    for step in range(2 * (n - 1)):
        msgs = []
        for i in range(n):
            if step < n - 1:     # phase 1: ReduceScatter
                c = (i - step) % n
            else:                # phase 2: AllGather
                c = (i + 1 - (step - (n - 1))) % n
            msgs.append((i, c, data[i][c]))
        for i, c, val in msgs:   # all sends happen at once
            j = (i + 1) % n      # right neighbour in the ring
            if step < n - 1:
                data[j][c] += val
            else:
                data[j][c] = val
            sent[i] += 1
    return data, sent

vecs = [[1, 2, 3, 4], [10, 20, 30, 40],
        [100, 200, 300, 400], [1000, 2000, 3000, 4000]]
out, sent = ring_allreduce(vecs)
print(out[0])
print(all(row == out[0] for row in out))
print(sent)
```

```text
[1111, 2222, 3333, 4444]
True
[6, 6, 6, 6]
```

- The code first gathers into `msgs` all chunks to be sent in a step and then applies them together, simulating all nodes sending at once.
- In the first N - 1 steps the received chunk is added (`+=`), and in the remaining N - 1 steps it overwrites with the fully summed chunk (`=`). The chunk numbers follow the rule of Table 5.
- The last line of output shows that each node sent 2(N - 1) = 6 chunks, that is, 2(N - 1)/N × S.

### 6.3 Scale-Up and Scale-Out Networks

Communication between GPUs in distributed training happens at two levels [5]. A training node holds 4-8 GPUs tied together by a high-speed interconnect such as NVLink, which is called intra-node communication. When a job needs more GPUs, communication between nodes goes over the network [5].

> **Definition:** A **scale-up network** is a network that ties the accelerators within one node or one rack together at very high bandwidth.

> **Definition:** A **scale-out network** is a network that interconnects many nodes and racks at data center scale.

Meta's training node connects 8 GPUs all to each other with NVSwitch and gives each GPU its own RDMA NIC. Jobs of 8 GPUs or fewer communicate within the node without the network, and in larger jobs the NIC accesses GPU memory directly without going through host memory [5].

Meta places two independent networks in its training clusters [5].

- **Frontend network:** Handles reading training data, saving checkpoints, and logging, and follows the hierarchy of the existing data center network.
- **Backend network:** A dedicated fabric that carries only training communication; it is a non-blocking structure giving high bandwidth, low latency, and lossless delivery between any two GPUs in the cluster, and it uses RoCEv2.

The AI Zone, the basic unit of the backend network, is a two-stage Clos. Rack training switches (RTSW) act as leaf switches and connect the GPUs in a rack with copper cables, and cluster training switches (CTSW) act as spine switches and connect all racks of the cluster. The CTSWs have deep buffers [5]. For larger jobs, a layer of aggregator training switches (ATSW) connects the CTSWs of a building; the links between AI Zones are oversubscribed by design and share load by ECMP. The scheduler therefore places jobs with knowledge of the topology to reduce traffic between AI Zones [5]. This is how the oversubscription of Section 1.2 and the Clos structure of Section 2 appear in an AI cluster. On such a cluster of 24,000 GPUs, a large Llama 3 model was trained on 16,000 GPUs [5].

### 6.4 Designs Fitted to AI Training Traffic

AI training traffic differs in character from the data center traffic of Section 4.1 [5].

- **Low entropy:** The flows are few and not diverse, and their patterns repeat and are predictable, so the hash collisions of Section 3.2 are frequent.
- **Burstiness:** Flows turn on and off at millisecond granularity, and when on, a single flow can send at up to the full NIC rate.
- **Pattern-dependent congestion:** Full-mesh patterns such as AlltoAll have many flows and relatively high entropy, but they produce microbursts even when traffic is spread evenly. Hierarchical patterns such as rings and trees have few flows, so traffic piles onto a few paths and congestion persists.

Instead of DCQCN, Meta co-designed the collective library and the RoCE transport and controlled congestion with receiver-driven traffic admission, in which the receiver allows sending when it is ready to receive [5].

On June 11, 2025, the Ultra Ethernet Consortium released UEC Specification 1.0, an Ethernet-based communication stack for AI and HPC. The specification covers every layer of the network stack, including NICs, switches, optics, and cables, and provides RDMA over Ethernet and IP [17]. Its design principles differ from those of the RoCE in Section 5 [6].

- **Tolerating loss:** It was designed primarily for best-effort (lossy) networks and also supports lossless fabrics. As an optional feature, a switch can trim the payload of a packet that would overflow its buffer and forward only the headers, so the receiver learns of the loss quickly.
- **Multipath:** It uses the paths evenly through the packet spraying of Section 3.3 and uses reliable unordered delivery as its default transport mode. It also has a mode for when ordered delivery is needed.
- **Congestion control:** It has a scheme in which the sender adjusts its window using ECN marks and RTT as signals, and a scheme in which the receiver hands out credits to senders. The receiver scheme is strong against incast but cannot handle congestion inside the network, so it is recommended together with the sender scheme.
- **Flow control:** As an optional feature it has credit-based flow control that can be used with PFC or in place of it and needs less buffer than PFC.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| In a data center, north-south traffic is much larger than east-west traffic. | **F.** One user request triggers many backend requests, so east-west traffic is several orders of magnitude larger. |
| With an oversubscription ratio of 4:1, a host gets only 25% of the NIC rate under the worst communication pattern. | **T.** The demand is four times the bandwidth provided, so each host gets 1/4. |
| A k-ary fat-tree must use switches with different port counts at each layer. | **F.** Every switch is the same commodity switch with k ports. |
| The flow hashing of ECMP splits paths according to flow size. | **F.** It splits only the number of flows, not their sizes, so large flows can collide. |
| A flow whose response is only two packets is more likely to recover a loss by timeout than by fast retransmit. | **T.** There are almost no following packets to produce three duplicate ACKs. |
| A DCTCP sender halves its congestion window every time it receives ECE. | **F.** It updates α by the marking fraction each window and reduces the window to cwnd × (1 - α/2). |
| RoCEv2 packets can cross IP routers. | **T.** They are carried inside UDP and IP headers, so they are routed by IP. |
| PFC stops transmission per priority, not for the whole link. | **T.** It applies the 802.3x PAUSE idea to each traffic class. |
| In ring AllReduce, the volume one node sends grows in proportion to the number of nodes. | **F.** It is 2(N - 1)/N × S, which never exceeds 2S. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| East-west traffic | Traffic between servers inside the data center, several orders of magnitude larger than the north-south traffic exchanged with users. |
| Bisection bandwidth | Over all splits of the nodes into two equal halves, the minimum total bandwidth of the links between the halves. |
| Oversubscription | The state in which host demand exceeds the bandwidth provided under the worst pattern; it lowers cost, but the rate of cross-rack traffic drops by that ratio. |
| Clos network | Connects identical commodity switches in several stages with many paths to obtain high bisection bandwidth; data centers use the folded Clos. |
| k-ary fat-tree | Builds k pods from k-port switches, with k³/4 hosts, k²/4 core switches, and (k/2)² shortest paths between pods, and has full bisection bandwidth. |
| ECMP and flow hashing | Picks one of the equal-cost next hops by a 5-tuple hash and fixes the path per flow, so there is no reordering, but large flows can collide. |
| Collision remedies | Raise entropy with more queue pairs and wider hash fields, assign paths centrally, or change the path per packet. |
| Incast | In the partition/aggregate pattern, synchronized responses overflow shallow switch buffers, and small responses suffer timeouts (RTOmin 300 ms) and miss deadlines. |
| DCTCP | The switch sets CE when the instantaneous queue exceeds K, and the sender updates α by the marking fraction and reduces to cwnd × (1 - α/2); used only inside a data center under one administrative domain. |
| RDMA and queue pairs | The NIC takes over transport functions and accesses remote memory without the kernel and CPU; work goes into queue pairs and results come back through the completion queue. |
| RoCEv2 | Carries InfiniBand transport packets inside UDP (port 4791) and IP so they can be routed, and gives ECMP entropy through the UDP source port. |
| PFC | Pauses and resumes the upstream per priority with XOFF and XON thresholds to prevent loss, and needs headroom proportional to the propagation delay. |
| Side effects of PFC | Spreading pauses cause HOL blocking and victim flows, cyclic dependencies cause deadlock, and a malfunctioning NIC causes a pause storm. |
| Collective communication | Operations such as Broadcast, Reduce, AllGather, ReduceScatter, AllReduce, and AlltoAll; the parallelism scheme decides which are used. |
| Ring AllReduce | Runs ReduceScatter and AllGather for N - 1 steps each so each node sends 2(N - 1)/N × S; the bandwidth term barely depends on N, while the latency term is proportional to N. |
| Scale-up and scale-out | GPUs within a node are tied by high-speed links such as NVLink, nodes by a backend Clos network such as RoCEv2, and data I/O is handled by the frontend network. |
| UEC 1.0 | An Ethernet stack for AI and HPC released in June 2025, with a loss-tolerant design, packet spraying, and sender and receiver congestion control. |

---

<br>

## Self-Check Questions

1. **Oversubscription:** A rack has 32 servers, each connected to the TOR switch at 100 Gbps, and the TOR switch has four 400 Gbps uplinks. (a) Find the oversubscription ratio. (b) Find the rate one server gets when all servers send out of the rack at once. (c) How many 400 Gbps uplinks are needed to reach 1:1?

   <details>
   <summary>Answer</summary>

   (a) The demand is 32 × 100 = 3,200 Gbps and the uplink capacity is 4 × 400 = 1,600 Gbps, so the ratio is 2:1. (b) 1,600 / 32 = 50 Gbps, half the NIC rate. (c) 3,200 / 400 = 8 uplinks are needed.

   </details>

2. **Scale of a fat-tree:** A k-ary fat-tree is built from 8-port switches. Find (a) the number of hosts, (b) the number of core switches, (c) the total number of switches, (d) the number of shortest paths between two hosts in different pods, and (e) the number of shortest paths between two hosts under different edge switches of the same pod.

   <details>
   <summary>Answer</summary>

   k = 8. (a) k³/4 = 512/4 = 128 hosts. (b) k²/4 = 16. (c) 32 edge, 32 aggregation, and 16 core switches, so 5k²/4 = 80. (d) (k/2)² = 16. (e) The path goes through one of the k/2 = 4 aggregation switches of the pod, so there are 4.

   </details>

3. **ECMP:** (a) In the hash-threshold method with a 16-bit key and 8 next hops, which next hop, counting from 0, does a flow with key 50,000 go to? (b) Two large flows, each wanting 100 Gbps, are hashed uniformly onto two 100 Gbps uplinks. Find the expected throughput of the two flows together.

   <details>
   <summary>Answer</summary>

   (a) The region size is 65,536 / 8 = 8,192, and the quotient of 50,000 ÷ 8,192 is 6, so it goes to next hop 6 (the seventh). (b) With probability 1/2 they pick different uplinks and get 200 Gbps, and with probability 1/2 they pick the same uplink and share 100 Gbps. The expectation is 0.5 × 200 + 0.5 × 100 = 150 Gbps, 75% of the ideal.

   </details>

4. **Incast:** Forty workers each send a 2 KB (two-packet) response to the aggregator at once. (a) Using the ACK rules of Chapter 8, explain why fast retransmit can hardly recover the loss of the second packet of a response. (b) With an RTT of 100 µs and an RTOmin of 200 ms, how many RTTs is one timeout? (c) Explain why reducing RTOmin alone does not solve all the problems of Section 4.1.

   <details>
   <summary>Answer</summary>

   (a) Fast retransmit needs three duplicate ACKs, but when the last packet is lost there are no following packets, so not a single duplicate ACK arises. The sender waits until the retransmission timer expires. (b) 200 ms / 100 µs = 2,000 RTTs. (c) Reducing RTOmin lowers the cost of a timeout, but the queuing delay in which short flows wait behind long flows that fill the queue remains.

   </details>

5. **DCTCP:** A sender with g = 1/16 has α = 0.5 and a congestion window of 80 packets. Every packet it sent in the last window was marked. (a) Find the new α. (b) Find the new congestion window. (c) Compare the result with the TCP of Chapter 9.

   <details>
   <summary>Answer</summary>

   (a) M = 1, so α = (15/16) × 0.5 + 1/16 = 0.46875 + 0.0625 = 0.53125. (b) 80 × (1 - 0.53125/2) = 80 × 0.734375 = 58.75 packets. (c) TCP halves the window to 40 packets regardless of the extent of congestion. DCTCP still reduces by less than half even though α has grown under prolonged congestion, and its reduction approaches TCP's as α approaches 1.

   </details>

6. **PFC:** (a) Explain, from how RoCE does transport, why RDMA over RoCE requires a lossless network. (b) With a distance of 100 m between switches, a propagation speed of 2 × 10⁸ m/s, and a link rate of 400 Gbps, find the lower bound on headroom using the simplified model of Section 5.3. (c) Explain how PFC stops flows that have nothing to do with the congestion.

   <details>
   <summary>Answer</summary>

   (a) RoCE adopted the InfiniBand transport protocol nearly as is and assumes lossless, in-order delivery, and when a loss occurs Go-Back-N resends every packet after it, so each loss is costly. (b) The one-way propagation delay is 100 / (2 × 10⁸) = 0.5 µs, and during the 1 µs round trip 400 × 10⁹ × 10⁻⁶ = 400,000 bits, that is, 50 KB, arrive additionally, so the headroom is at least 50 KB. (c) When the ingress queue of the congested port exceeds XOFF, it pauses that priority at the upstream port, and when the upstream port's queue fills, it pauses its own upstream in turn. The paused queues also hold packets heading to destinations other than the congestion point, so those flows stop too.

   </details>

7. **Ring AllReduce:** Sixteen GPUs AllReduce gradients of 2 GB each. Each GPU can send at 100 GB/s and each step has a latency of 5 µs. Find (a) the volume one GPU sends in ring AllReduce, (b) the bandwidth term and the latency term, and (c) the volume one GPU sends when every GPU sends its whole gradient to every other GPU.

   <details>
   <summary>Answer</summary>

   (a) 2 × 15 / 16 × 2 = 3.75 GB. (b) The bandwidth term is 3.75 / 100 = 37.5 ms, and the latency term is 2 × 15 = 30 steps × 5 µs = 150 µs. (c) 2 GB goes to 15 GPUs, so 30 GB, 8 times the ring.

   </details>

---

<br>

## References

1. "Topologies," *CS 168 Textbook*, Univ. of California, Berkeley. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/datacenter/topology.html
2. M. Al-Fares, A. Loukissas, and A. Vahdat, "A Scalable, Commodity Data Center Network Architecture," in *Proc. ACM SIGCOMM*, 2008, pp. 63-74. [Online]. Available: https://doi.org/10.1145/1402958.1402967
3. "Routing," *CS 168 Textbook*, Univ. of California, Berkeley. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/datacenter/datacenter-routing.html
4. C. Hopps, "Analysis of an Equal-Cost Multi-Path Algorithm," RFC 2992, Nov. 2000. [Online]. Available: https://www.rfc-editor.org/rfc/rfc2992
5. A. Gangidi et al., "RDMA over Ethernet for Distributed AI Training at Meta Scale," in *Proc. ACM SIGCOMM*, 2024, pp. 57-70. [Online]. Available: https://doi.org/10.1145/3651890.3672233
6. T. Hoefler et al., "Ultra Ethernet's Design Principles and Architectural Innovations," arXiv:2508.08906, Aug. 2025. [Online]. Available: https://arxiv.org/abs/2508.08906
7. "Congestion Control," *CS 168 Textbook*, Univ. of California, Berkeley. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/datacenter/datacenter-cc.html
8. M. Alizadeh et al., "Data Center TCP (DCTCP)," in *Proc. ACM SIGCOMM*, 2010, pp. 63-74. [Online]. Available: https://doi.org/10.1145/1851182.1851192
9. S. Bensley, D. Thaler, P. Balasubramanian, L. Eggert, and G. Judd, "Data Center TCP (DCTCP): TCP Congestion Control for Data Centers," RFC 8257, Oct. 2017. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8257
10. "Host Networking," *CS 168 Textbook*, Univ. of California, Berkeley. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/datacenter/host-networking.html
11. C. Guo et al., "RDMA over Commodity Ethernet at Scale," in *Proc. ACM SIGCOMM*, 2016, pp. 202-215. [Online]. Available: https://doi.org/10.1145/2934872.2934908
12. NVIDIA, "RDMA over Converged Ethernet," *NVIDIA DOCA SDK Documentation*, 2025. [Online]. Available: https://docs.nvidia.com/doca/sdk/rdma-over-converged-ethernet.pdf
13. IEEE 802.1 Working Group, "802.1Qbb - Priority-based Flow Control." Accessed: Dec. 20, 2026. [Online]. Available: https://1.ieee802.org/dcb/802-1qbb/
14. "Collective Operations," *CS 168 Textbook*, Univ. of California, Berkeley. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/beyond-client-server/collective-operations.html
15. "Collective Implementations," *CS 168 Textbook*, Univ. of California, Berkeley. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/beyond-client-server/collective-implementations.html
16. NVIDIA, "Performance reported by NCCL tests," *nccl-tests*, GitHub. Accessed: Dec. 20, 2026. [Online]. Available: https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md
17. Linux Foundation, "UEC Launches Spec 1.0 Transforming Ethernet for AI and HPC at Scale," press release, Jun. 11, 2025. [Online]. Available: https://www.linuxfoundation.org/press/uec-launches-spec-1.0
