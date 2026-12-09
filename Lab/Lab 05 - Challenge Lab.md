## Lab 05: Challenge Lab

Use Packet Tracer to draw the network below.

<img width="748" height="408" alt="Screenshot 2026-12-09 at 5 57 35 PM" src="https://github.com/user-attachments/assets/eb5005ee-7021-4911-b058-7777154b0845" />

Give the IP addressing for all PC and Routers in the table below. Assume the network mask is 255.255.255.0. You can only use *static route*. No dynamic route.

| No | Description | IP Address | Default Gateway |
| :--- | :--- | :--- | :--- |
| 1 | PC_G | 192.168.1.1 | 192.168.1.100 |
| 2 | PC_D | 192.168.2.1 | 192.168.2.100 |
| 3 | PC_E | 192.168.4.1 | 192.168.4.200 |
| 4 | PC_F | 192.168.3.1 | 192.168.3.100 |
| 5 | RTA Fa0/0 | 192.168.1.100 | N/A |
| 6 | RTA Fa0/1 | 192.168.7.150 | N/A |
| 7 | RTB Fa0/0 | 192.168.2.100 | N/A |
| 8 | RTB Fa0/1 | 192.168.6.150 | N/A |
| 9 | RTC Fa0/0 | 192.168.3.100 | N/A |
| 10 | RTC Fa0/1 | 192.168.5.150 | N/A |
| 11 | RTD Fa0/0 | 192.168.7.200 | N/A |
| 12 | RTD Fa0/1 | 192.168.6.200 | N/A |
| 13 | RTD Fa1/0 | 192.168.5.200 | N/A |
| 14 | RTD Fa1/1 | 192.168.4.200 | N/A |

### a) Make sure that all PCs and routers can ping each other. If everybody can ping, then your network is correct. Save this file as `StaticRoute.pkt` onto the disk.
#### RTA
```text
C    192.168.1.0/24 is directly connected, FastEthernet0/1
S    192.168.2.0/24 [1/0] via 192.168.7.200
S    192.168.3.0/24 [1/0] via 192.168.7.200
S    192.168.4.0/24 [1/0] via 192.168.7.200
S    192.168.5.0/24 [1/0] via 192.168.7.200
S    192.168.6.0/24 [1/0] via 192.168.7.200
C    192.168.7.0/24 is directly connected, FastEthernet0/0
```

#### RTB
```text
S    192.168.1.0/24 [1/0] via 192.168.6.200
C    192.168.2.0/24 is directly connected, FastEthernet0/1
S    192.168.3.0/24 [1/0] via 192.168.6.200
S    192.168.4.0/24 [1/0] via 192.168.6.200
S    192.168.5.0/24 [1/0] via 192.168.6.200
C    192.168.6.0/24 is directly connected, FastEthernet0/0
S    192.168.7.0/24 [1/0] via 192.168.6.200
```

#### RTC
```text
S    192.168.1.0/24 [1/0] via 192.168.5.200
S    192.168.2.0/24 [1/0] via 192.168.5.200
C    192.168.3.0/24 is directly connected, FastEthernet0/0
S    192.168.4.0/24 [1/0] via 192.168.5.200
C    192.168.5.0/24 is directly connected, FastEthernet0/1
S    192.168.6.0/24 [1/0] via 192.168.5.200
S    192.168.7.0/24 [1/0] via 192.168.5.200
```

#### RTD
```text
S    192.168.1.0/24 [1/0] via 192.168.7.150
S    192.168.2.0/24 [1/0] via 192.168.6.150
S    192.168.3.0/24 [1/0] via 192.168.5.150
C    192.168.4.0/24 is directly connected, FastEthernet1/1
C    192.168.5.0/24 is directly connected, FastEthernet1/0
C    192.168.6.0/24 is directly connected, FastEthernet0/1
C    192.168.7.0/24 is directly connected, FastEthernet0/0
```

### b) Remove the static route on each router and repeat the configuration with a dynamic routing protocol. Once it is working, save this file as `RIP.pkt` onto the disk.
#### RTA
```text
R    192.168.1.0/24 [120/1] via 192.168.7.150, 00:00:26, FastEthernet0/0
R    192.168.2.0/24 [120/1] via 192.168.6.150, 00:00:00, FastEthernet0/1
R    192.168.3.0/24 [120/1] via 192.168.5.150, 00:00:01, FastEthernet1/0
C    192.168.4.0/24 is directly connected, FastEthernet1/1
C    192.168.5.0/24 is directly connected, FastEthernet1/0
C    192.168.6.0/24 is directly connected, FastEthernet0/1
C    192.168.7.0/24 is directly connected, FastEthernet0/0

```

#### RTB
```text
R    192.168.1.0/24 [120/2] via 192.168.6.200, 00:00:07, FastEthernet0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/1
R    192.168.3.0/24 [120/2] via 192.168.6.200, 00:00:07, FastEthernet0/0
R    192.168.4.0/24 [120/1] via 192.168.6.200, 00:00:07, FastEthernet0/0
R    192.168.5.0/24 [120/1] via 192.168.6.200, 00:00:07, FastEthernet0/0
C    192.168.6.0/24 is directly connected, FastEthernet0/0
R    192.168.7.0/24 [120/1] via 192.168.6.200, 00:00:07, FastEthernet0/0
```

#### RTC
```text
R    192.168.1.0/24 [120/2] via 192.168.5.200, 00:00:05, FastEthernet0/1
R    192.168.2.0/24 [120/2] via 192.168.5.200, 00:00:05, FastEthernet0/1
C    192.168.3.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/1] via 192.168.5.200, 00:00:05, FastEthernet0/1
C    192.168.5.0/24 is directly connected, FastEthernet0/1
R    192.168.6.0/24 [120/1] via 192.168.5.200, 00:00:05, FastEthernet0/1
R    192.168.7.0/24 [120/1] via 192.168.5.200, 00:00:05, FastEthernet0/1
```

#### RTD
```text
R    192.168.1.0/24 [120/1] via 192.168.7.150, 00:00:26, FastEthernet0/0
R    192.168.2.0/24 [120/1] via 192.168.6.150, 00:00:00, FastEthernet0/1
R    192.168.3.0/24 [120/1] via 192.168.5.150, 00:00:01, FastEthernet1/0
C    192.168.4.0/24 is directly connected, FastEthernet1/1
C    192.168.5.0/24 is directly connected, FastEthernet1/0
C    192.168.6.0/24 is directly connected, FastEthernet0/1
C    192.168.7.0/24 is directly connected, FastEthernet0/0
```

### c) Reuse the `RIP.pkt` file. Let's say `RTA`, `RTB`, and `RTD` can support RIP and are configured to support RIP. However, `RTC` can only run Static Route (no RIP). Configure the network so that all PCs can ping each other.
#### RTA
```text
C    192.168.1.0/24 is directly connected, FastEthernet0/1
R    192.168.2.0/24 [120/2] via 192.168.7.200, 00:00:07, FastEthernet0/0
S    192.168.3.0/24 [1/0] via 192.168.7.200
R    192.168.4.0/24 [120/1] via 192.168.7.200, 00:00:07, FastEthernet0/0
R    192.168.5.0/24 [120/1] via 192.168.7.200, 00:00:07, FastEthernet0/0
R    192.168.6.0/24 [120/1] via 192.168.7.200, 00:00:07, FastEthernet0/0
C    192.168.7.0/24 is directly connected, FastEthernet0/0
```

#### RTB
```text
R    192.168.1.0/24 [120/2] via 192.168.6.200, 00:00:03, FastEthernet0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/1
S    192.168.3.0/24 [1/0] via 192.168.6.200
R    192.168.4.0/24 [120/1] via 192.168.6.200, 00:00:03, FastEthernet0/0
R    192.168.5.0/24 [120/1] via 192.168.6.200, 00:00:03, FastEthernet0/0
C    192.168.6.0/24 is directly connected, FastEthernet0/0
R    192.168.7.0/24 [120/1] via 192.168.6.200, 00:00:03, FastEthernet0/0
```

#### RTC
```text
S    192.168.1.0/24 [1/0] via 192.168.5.200
S    192.168.2.0/24 [1/0] via 192.168.5.200
C    192.168.3.0/24 is directly connected, FastEthernet0/0
S    192.168.4.0/24 [1/0] via 192.168.5.200
C    192.168.5.0/24 is directly connected, FastEthernet0/1
S    192.168.6.0/24 [1/0] via 192.168.5.200
S    192.168.7.0/24 [1/0] via 192.168.5.200
```

#### RTD
```text
R    192.168.1.0/24 [120/1] via 192.168.7.150, 00:00:23, FastEthernet0/0
R    192.168.2.0/24 [120/1] via 192.168.6.150, 00:00:00, FastEthernet0/1
S    192.168.3.0/24 [1/0] via 192.168.5.150
C    192.168.4.0/24 is directly connected, FastEthernet1/1
C    192.168.5.0/24 is directly connected, FastEthernet1/0
C    192.168.6.0/24 is directly connected, FastEthernet0/1
C    192.168.7.0/24 is directly connected, FastEthernet0/0
```

### d) Compare the following and fill in the blank.
| No | Description | Static Routing | Dynamic Routing |
| :--- | :--- | :--- | :--- |
| 1 | Amount of time to configure (minutes) | Slower | Faster |
| 2 | Amount of time to check (minutes) | Slower | Faster |
| 3 | Probability of misconfiguration | Higher | Lower |
| 4 | Ease of troubleshooting in case of misconfiguration | Harder | Easier |

### Reflection Questions
#### 1. Comment on your experience using static route.
Static routing required me to route all possible IP address hops in every router. Manually typing it in a big network took more time, and it is easier to make typos or miss some routes.

#### 2. Comment on your experience using RIP.
Configuring RIP was much faster and resulted in fewer mistakes because I only had to write all connected networks for that router instead of all possible IP address hops.

#### 3. Comment on your experience using both static route and RIP.
While RIP-enabled routers shared routes automatically among themselves, I had to manually configure static routes on the non-RIP router and redistribute or add matching static routes on the neighboring RIP router, so traffic could travel both ways without blackholing.
