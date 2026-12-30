# osi-model-packet-trace-packet-tracer
Cisco Packet Tracer lab: tracing a packet across two networks and a router, and analysing de-encapsulation at the server using the OSI Model tab.
# OSI Model Packet Trace (Cisco Packet Tracer)

## Overview
This project uses Packet Tracer **Simulation mode** to follow a packet from a PC in one network to a server in another network, across a router. At the server, the **OSI Model tab** shows how each layer checks its header, removes it, and passes the data upward (de-encapsulation).

## Topology
![Network Topology](OSI-topology.png)

## Network Design

| Device | IP address | Network |
|--------|-----------|---------|
| PC0 | 192.168.10.10 | 192.168.10.0/24 |
| PC1 | 192.168.10.11 | 192.168.10.0/24 |
| Router0 Fa0/0 | `192.168.10.1` | 192.168.10.0/24 |
| Router0 Fa0/1 | `192.168.20.1` | 192.168.20.0/24 |
| Server0 | 192.168.20.10 | 192.168.20.0/24 |
| PC2 | 192.168.20.11 | 192.168.20.0/24 |

- **Network 1 (yellow):** PC0 and PC1 connected to Switch0
- **Network 2 (blue):** Server0 and PC2 connected to Switch1
- **Router0** connects the two networks
- Server0 has HTTP and DNS services enabled

## Packet Analysed
- **Source:** PC0 (192.168.10.10)
- **Destination:** Server0 (192.168.20.10)
- **Mode:** Simulation, with filters set to ARP, DNS, HTTP, ICMP, TCP and UDP

## Layer-by-Layer Analysis at Server0

### Layer 1: Physical
FastEthernet0 receives the frame.

![Layer 1](osi-server0-layer1.png)

### Layer 2: Data Link
The frame's destination MAC address matches the receiving port's MAC address, so the device accepts the frame and removes the Ethernet II header.

![Layer 2](osi-server0-layer2.png)

### Layer 3: Network
The destination IP address (192.168.20.10) matches the server's own address, so the device removes the IP header. The source IP is 192.168.10.10 (PC0).

![Layer 3](osi-server0-layer3.png)

### Layer 4: Transport
A TCP segment from source port 1027 to destination port 80. In this capture, the segment is a TCP ACK, and the device sets the connection state to CLOSED, which means the TCP session is ending.

![Layer 4](osi-server0-layer4.png)

### Layers 5 to 7
Not active in this capture, because the segment carries no request for the application to process.

## Key Findings
- **De-encapsulation works bottom-up.** Each layer checks its own header, removes it, and passes the data to the layer above.
- **Layer 2 uses MAC addresses, Layer 3 uses IP addresses, Layer 4 uses port numbers.**
- **IP addresses stay the same end to end** (PC0 to Server0), even though the packet crossed a router.
- **Port 80** is the HTTP service on the server. **Port 1027** is the temporary port chosen by the client.
- **PDU names by layer:** data, segment (L4), packet (L3), frame (L2), bits (L1).

## Technologies Used
- OSI model and TCP/IP concepts
- Encapsulation and de-encapsulation
- TCP, IP and Ethernet headers
- Packet Tracer Simulation mode and OSI Model tab
- Cisco 2811 router and 2960 switches

## How to Reproduce
1. Open `OSI-topology.pkt` in Cisco Packet Tracer.
2. Switch to **Simulation** mode and click **Reset Simulation**.
3. On PC0, open **Desktop > Web Browser** and visit `http://192.168.20.10`.
4. Press **Capture / Forward** to step through the events.
5. Click an event for Server0, open the **OSI Model** tab, and use **Next Layer** to see each layer.

## Result
The analysis shows how Server0 receives a frame from another network and processes it layer by layer, from the physical port up to the TCP port, confirming that the headers are removed in the correct order.

## Future Improvements
- Add traces at PC0, Switch0 and Router0 to show encapsulation and the change of MAC addresses at the router
- Add a layer-by-layer troubleshooting exercise
