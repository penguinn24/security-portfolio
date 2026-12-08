# Network Testbed – GVSU Capstone

**Team project** (5 people). Full code and documentation:
[team repository](https://github.com/Seeeelim/Network-Testbed)

## What we built
A visual network testbed that lets researchers simulate healthcare network
topologies, generate realistic background traffic, and observe the effects
of network attacks using D-ITG and Scapy-based attack scripts.

## My contribution
- Generated simulated traffic with D-ITG to flow through the topologies,
  including traffic that mimics attacks
- Built a graphical user interface for running premade attacks and
  configuring custom traffic

## Attack scenarios
- **TCP SYN flood:** Sends a large number of SYN packets and never completes
  the handshake, which slowed or stopped the target from receiving packets.
- **ARP spoofing:** Sends fake ARP messages claiming to be another device,
  such as the router, so other devices send their packets to the attacker.

## What I learned
I learned how to simulate traffic in a virtual environment from the command
line and then wrap it in a GUI. I also learned what it's like to work on a
team: each person owned a part of the project, and putting them together
produced something better than we expected.
