## Lab 6: Single Spanning Tree Protocol

## Cisco Instructions
### 1. Drag a switch 2950 into the packet tracer 

### 2. Click on the switch

### 3. Click on the CLI . You will see something like this
```
Motherboard revision number: A0
Model number: WS-C2950-24
System serial number: FHK0610Z0WC
Switch >
```

### 4. Type: enable
```cisco
Switch >enable

You will go to the privilege mode
Switch#
```

### 5. Switch# show ver
```
Cisco Internetwork Operating System Software
IOS (tm) C2950 Software (C2950-I6Q4L2-M), Version 12.1(22)EA4, RELEASE SOFTWARE(fc1)
Copyright (c) 1986-2005 by cisco Systems, Inc.
Compiled Wed 18-May-05 22:31 by jharirba
Image text-base: 0x80010000, data-base: 0x80562000
ROM: Bootstrap program is is C2950 boot loader
Switch uptime is 59 seconds
System returned to ROM by power-on
Cisco WS-C2950-24 (RC32300) processor (revision C0) with 21039K bytes of memory.
Processor board ID FHK0610Z0WC
Last reset from system-reset
Running Standard Image
24 FastEthernet/IEEE 802.3 interface(s)
32K bytes of flash-simulated non-volatile configuration memory.
Base ethernet MAC Address: 0060.707B.6ADD
Motherboard assembly number: 73-5781-09
Power supply part number: 34-0965-01
Motherboard serial number: FOC061004SZ
Power supply serial number: DAB0609127D
Model revision number: C0
Motherboard revision number: A0
--More--
```

### 6. To show the spanning-tree port states
```cisco
Switch#show spanning-tree vlan 1
```

```
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0060.2F6C.2725
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0060.2F6C.2725
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    P2p
```

The 3rd column (BOLD) shows the port state, FWD Forwarding, BLK = Blocking. There are few things you can configure to influence STP algorithm

#### 1. Change the port speed
```cisco
speed {10 | 100 | 1000 | auto}
```

#### 2. Change the STP cost for the port
```cisco
spanning-tree cost <cost>
```

#### 3. Change the Switch bridge priority
```cisco
spanning-tree vlan <vlan-id> priority <priority>
```

#### 4. Change the port priority
```cisco
spanning-tree port-priority <priority>
```

## Question 1
Use only the above command and configure a network below.

<img width="586" height="338" alt="Screenshot 2026-12-16 at 5 11 28 PM" src="https://github.com/user-attachments/assets/2ca47d1e-9f42-4c12-b3af-124204da03c7" />

Once you finish, show it to your instructor. Please treat every lab as a quiz or lab test then you can learn better. Try to answer the question below.

### Q1.1: What is the default bridge Priority for Cisco Switches?
32768

### Q1.2: How to ensure that Switch_B to become the Root Bridge without changing the default bridge priority in Switch_A, B and C?
STP breaks the tie using the lowest Bridge ID (Bridge Priority + MAC address). Therefore, Switch_B must have the lowest
MAC address among Switch_A, Switch_B, and Switch_C.

### Q1.3: What is the command to make Switch_B become the Root Bridge?
```cisco
configure terminal
spanning-tree vlan 1 root primary
```

### Q1.4: Suppose the word “primary” or “secondary” is disallowed in the command. What is the other command to enable switch to become the Root Bridge.
```cisco
configure terminal
spanning-tree vlan 1 priority 4096
```

### Q1.5: You don’t know what bridge priority is set in other bridges. You set Switch_B bridge priority to zero. What will happen to switch? Explain.
Switch_B is guaranteed to become the Root Bridge. Because STP elects the Root Bridge based on the lowest Bridge ID
(Bridge Priority + MAC Address). Because 0 is the lowest possible bridge priority value, Switch_B will beat any switch with
a higher priority

### Q1.6: Assume all bridge priorities are 32768, you want Switch_B to become the Root Bridge, however you cannot access the console port and telnet line for Switch_B. How do you ensure Switch_B become the Root Bridge without configuring Switch_B itself?
Increase the bridge priority on all other switches (Switch_A and Switch_C) to a value higher than 32768

## Question 2 : STP configuration

<img width="607" height="389" alt="Screenshot 2026-12-16 at 5 17 25 PM" src="https://github.com/user-attachments/assets/33c1e116-ca31-43ef-b35e-1bb4c4d901b3" />

### Q2.1: Describe how you configure /design the network ensure certain ports are blocked
#### Switch 7:
```cisco
configure terminal
spanning-tree vlan 1 root primary
```

#### Switch 4:
```cisco
configure terminal
spanning-tree vlan 1 root secondary
```

## Question 3. Tough Question

<img width="403" height="273" alt="Screenshot 2026-12-16 at 5 18 56 PM" src="https://github.com/user-attachments/assets/0b87c4e2-87f7-4ec8-9155-5309d6f5224e" />

Configure the above network with PC1 and PC2 in the same subnet. Make sure that Switch A has a smaller MAC address than Switch B and port fa0/1 on switch A is blocked.

There are 3 different ways to achieve the above configuration. Write down all the 3 configuration on switch A and switch B.

### Q3.1: First Method
#### Switch 10:
```cisco
configure terminal
spanning-tree vlan 1 root primary
interface FastEthernet0/9
spanning-tree port-priority 64
interface FastEthernet0/1
spanning-tree port-priority 128
```

### Q3.2: Second Method
#### Switch 9:
```cisco
configure terminal
interface FastEthernet0/9
spanning-tree cost 10
interface FastEthernet0/1
spanning-tree cost 50
```

#### Switch 10:
```cisco
configure terminal
spanning-tree vlan 1 root primary
```

### Q3.3: Third Method
#### Switch 9:
```cisco
configure terminal
interface FastEthernet0/1
speed 10
interface FastEthernet0/9
speed 100
```

#### Switch 10:
```cisco
configure terminal
spanning-tree vlan 1 root primary
```

## Reflection Questions

### 1. What is the primary purpose of the Spanning Tree Protocol (STP) in a network?
Prevent Layer 2 loops in a switched network that has redundant links while still maintaining redundancy. Without STP, redundant paths can cause broadcast storms, MAC address table instability, and duplicate frames, which quickly degrade or bring down the network. STP logically blocks redundant paths so there is a single loop-free active topology, and it can unblock a backup path if an active link fails.

### 2. What is the main component in selecting a Root Bridge?
Swtich with the lowest priority, where the Root ID and Bridge ID share the same MAC address

### 3. Define block port in STP.
A blocked port is a switch port that does not forward user data frames and does not learn MAC addresses from incoming frames, in order to prevent a Layer 2 switching loop. However, it continues to listen to Bridge Protocol Data Units so the switch can monitor the network topology and transition the port into forwarding if an active path fails.
