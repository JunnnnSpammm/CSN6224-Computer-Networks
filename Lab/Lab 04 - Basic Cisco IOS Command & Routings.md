## Lab 4: Basic Cisco IOS Command & Routings

## Basic CISCO IOS Command References
### 1. You must understand various configuration modes. Most beginners get confused with various router modes. You must understand the following:
1. Which configuration mode you are currently in.
2. Which configuration mode you need to go to for certain commands and how to get there. E.g., let's say you want to configure the Ethernet Interface. You should go to privilege mode then to global configuration mode then to Interface configuration Mode.

| Mode Description | Mode Prompt | Purposes |
| --- | --- | --- |
| **User Exec Mode** | `Router>` | Can execute basic command to show some basic output like routing table, etc. |
| **Privileged Exec Mode** | `Router#` | Can execute privileged command to show certain output, save, erase config file |
| **Global Configuration Mode** | `Router(config)#` | Initial steps to configure everything |
| **Router Configuration Mode** | `Router(config-router)#` | Configure routing |
| **Interface Configuration Mode** | `Router(config-if)#` | Configure a particular interface |
| **Sub-Interface Configuration Mode** | `Router(config-ifsub)#` | Configure a particular sub-interface |

Command is written in bold italic.
| Mode Prompt | How to Get There |
| --- | --- |
| `Router>` | Normal login or enter password upon telnet |
| `Router#` | `Router> enable`<br>Then enter password<br>`Router#` |
| `Router(config)#` | `Router# configure terminal`<br>`Router(config)#` |
| `Router(config-router)#` | `Router(config)# router rip`<br>`Router(Config-router)#` |
| `Router(config-if)#` | `Router(config)# interface fastethernet 0/0`<br>Interface type slot port<br>`Router(config-if)#` |
| `Router(config-ifsub)#` | `Router(config-if)#`<br>Find out yourself. Let me know when you are successful |

### 2. Basic IOS Command Input

IOS has an intelligent command interpreter.

Let's say you don't know a particular command and available options; all you need to do is type `?` and `?` until you get the right command.

E.g., `show ip route`

* `show?`
* `show ip ?`
* `show ip route`

Sometimes, you will get a `^` symbol which points to the location of the errors. All you need to do is change the symbol to `?` so that all the available options are shown.

For some commands, there is no need for you to enter the whole command; a string that can uniquely identify the command will be sufficient.

E.g., instead of typing:
```text
Router# configure terminal
```

You can type:
```text
Router# config term
```

### 3. What is the command to show the current configuration?
```cisco
show running-config
```

### 4. What is the command to show the startup configuration?
```cisco
show startup-config
```

### 5. What is the command to show the list of interface available in the router?
```cisco
show ip interface brief
```

### 6. Saving Cisco configuration file
```cisco
write memory

# OR

copy running-config startup-config
```

### 7. Configure Router Name, Hostname = LABA
```cisco
configure terminal
hostname LABA
end
```

### 8. Turn off name services. Sometimes when you type something wrong, it turns out to be translating xyz… domain etc on the Cisco console screen. (A total waste of time)
```cisco
configure terminal
no ip domain-lookup
end
```

### 9. What is the specific keys stroke to terminate this time consuming “Translating xxxx”?
Ctrl + Shift + 6

### 10. Login banner message. Display the login banner. Add a login Banner " Welcome to TSN2201 class" into the router
```cisco
configure terminal
banner login #Welcome to TSN2201 class#
end
write memory
```

### 11. Assign enable password to router
```cisco
configure terminal
enable password password

# OR

configure terminal
enable secret password
```

The next time, when you type `Router>enable`, it will prompt you for a password.

### 12. Configure Router Ethernet Interface; sometimes it is better to do `Router#show interface` command first to get the correct interface number before you proceed to configure a particular interface.
```cisco
configure terminal
interface FastEthernet0/0
ip address 192.168.2.100 255.255.255.0
no shutdown
exit
show ip interface brief
```

### 13. Configure Router Serial Interface
```cisco
configure terminal
interface serial0/0/0
ip address 192.168.2.100 255.255.255.0
no shutdown
exit
show ip interface brief
```

#### 14. Configure Router Loopback Interface
```cisco
configure terminal
interface loopback 0
ip address 192.168.2.100 255.255.255.0
no shutdown
exit
show ip interface brief
```

## Understanding Routing Using Packet Tracer

### 15. Network Mask & Packet Tracer Steps
The network mask is `255.255.255.0`.

#### i). Steps
To configure the IP Address & routing on the router:
    1. Double-click the router. A pop-up window will come up.
    2. Select the middle sub-menu (`config`).
    3. To configure IP address, select the interfaces.
    4. To configure routing, select routing.

### 16. Use packet tracer to draw and simulate the following network below

<img width="826" height="392" alt="Screenshot 2026-12-02 at 5 50 19 PM" src="https://github.com/user-attachments/assets/161ea8f4-f62d-446d-b30c-bf69190d89aa" />

Fill in the blank to provide your own addressing:

| No | Name | Value |
| :--- | :--- | :--- |
| 1 | Network Mask (for the whole network) | `255.255.255.0` |
| 2 | Network 1 Address | `192.168.1.x/24` |
| 3 | Network 2 Address | `192.168.2.x/24` |
| 4 | Network 3 Address | `192.168.3.x/24` |

### 17. Static Routing
1. Give your own IP addressing for the above network.
2. Configure static routing on Router1 and Router2.
3. Make sure that every station including the router can ping every other station. Then, your configuration is correct.
4. After all PCs can ping each other, double-click each router, go to the CLI Menu on each router, type `"show ip route"`, and record the output:

```cisco
Router1# show ip route
C 192.168.1.0/24 is directly connected, FastEthernet0/0
C 192.168.2.0/24 is directly connected, FastEthernet0/1
S 192.168.3.0/24 [1/0] via 192.168.2.200
```

```cisco
Router2 # show ip route
S 192.168.1.0/24 [1/0] via 192.168.2.100
C 192.168.2.0/24 is directly connected, FastEthernet0/1
C 192.168.3.0/24 is directly connected, FastEthernet0/0
```

### 18. Default Routing
1. Give your own IP addressing for the above network.
2.  Configure static routing on Router1 and default route on Router2.
3. Make sure that every station including the router can ping every other station. Then, your configuration is correct.
4. After all PCs can ping each other, double-click each router, go to the CLI Menu on each router, type `"show ip route"`, and record the output:

```cisco
Router1# show ip route
C 192.168.1.0/24 is directly connected, FastEthernet0/0
C 192.168.2.0/24 is directly connected, FastEthernet0/1
S* 0.0.0.0/0 [1/0] via 192.168.2.200
```

```cisco
Router2 # show ip route
C 192.168.2.0/24 is directly connected, FastEthernet0/1
C 192.168.3.0/24 is directly connected, FastEthernet0/0
S* 0.0.0.0/0 [1/0] via 192.168.2.100
```

### 19. Dynamic Routing (RIP)
1. Give your own IP addressing for the above network.
2. Configure RIP routing on Router1 and Router2.
3. Make sure that every station including the router can ping every other station. Then, your configuration is correct.
4. After all PCs can ping each other, double-click each router, go to the CLI Menu on each router, type `"show ip route"`, and record the output:

```cisco
Router1# show ip route
C 192.168.1.0/24 is directly connected, FastEthernet0/0
C 192.168.2.0/24 is directly connected, FastEthernet0/1
R 192.168.3.0/24 [120/1] via 192.168.2.200, 00:00:06, FastEthernet0/1
```

```cisco
Router2 # show ip route
R 192.168.1.0/24 [120/1] via 192.168.2.100, 00:00:15, FastEthernet0/1
C 192.168.2.0/24 is directly connected, FastEthernet0/1
C 192.168.3.0/24 is directly connected, FastEthernet0/0
```

## Reflection Questions

### 1. Why is routing important in computer networking?
Routing determines the best path for data packets to travel from a source network to a destination network across interconnected devices. Without routing, devices on different subnets or networks could not communicate with one another.

### 2. Name the three different types of routing that you have executed.
Static routing, default routing, dynamic routing (RIP).

### 3. When do we usually use the default route?
Networks with only one gateway to the rest of the network, reducing administrative overhead and memory and CPU usage on routers where sending unknown traffic to a single next-hop gateway is sufficient.
