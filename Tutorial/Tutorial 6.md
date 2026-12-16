## Part A: Structured

### 1. Why is flow control needed?
Flow control is needed to prevent a fast sender from transmitting data faster than a slower receiver can process or store it. Without flow control, the receiver's buffer can overflow, causing frames to be dropped and requiring retransmissions that waste bandwidth.

### 2. List two differences between Go-Back-N and Selective Repeat Protocol
* Go-Back-N retransmits the damaged/lost frame*and all subsequent frames in the window even if they arrived intact, whereas Selective Repeat retransmits only the specific damaged or lost frame(s)
* Selective Repeat uses a receiver window (typically up to $2^{m-1}$) to buffer out-of-order frames until the missing frame arrives, whereas a standard Go-Back-N receiver discards out-of-order frames and keeps a receive window size of `1`.

### 3. Describe the differences between Stop and Wait, GoBackN and Selective Repeat during flow control.
* **Stop-and-Wait:** Uses a window size of `1`, the sender sends one frame and waits for an ACK before sending the next. It is simple and prevents buffer overflow, but has poor channel utilization when the bandwidth-delay product is large.
* **Go-Back-N:** Uses a sliding send window of size up to $2^m - 1$ to keep multiple frames in flight, improving link utilization, while relying on cumulative ACKs and a receive window of `1` to keep flow and ordering simple.
* **Selective Repeat:** Uses sliding windows of size up to $2^{m-1}$ at both sender and receiver, allowing pipelined transmission and out-of-order buffering so fewer frames are retransmitted when congestion or link delays occur.

### 4. How does CSMA/CD monitor the channel?
1. A station senses the carrier before transmitting; if the medium is idle, it begins sending, and if busy, it defers.
2. While transmitting, the station continues monitoring the channel for a collision.
3. If a collision is detected before the end of transmission, the station immediately stops sending data, transmits a jam signal to notify all stations, and waits a backoff interval before retrying.

### 5. Explain how the token-passing protocol answers these questions:
#### a. What should be done if the medium is busy?
A station cannot transmit until it captures the free token circulating around the ring/logical ring. If the medium/token is currently held by another station, the waiting station simply waits until the token passes to it.

#### b. What should the station do if there is an access conflict?
Because only the station holding the token is permitted to transmit at a given time, access conflicts do not occur during normal operation.

### 6. What is the advantage of controlled access over random access?
Controlled access eliminates collisions and provides predictable/bounded access because stations coordinate who transmits next rather than contending simultaneously on the shared medium.

### 7. The stations on a wireless ALOHA network are a maximum of 900 km apart. Assume that signals propagate at 3 × 108 m/s, Calculate Tp (propagation delay time). Assume the number of attempts K=2, identify the range of R (random number) and values for TB. (back-off time)
$$T_p = \frac{d}{v} = \frac{900 \times 10^3\text{ m}}{3 \times 10^8\text{ m/s}} = 3 \times 10^{-3}\text{ s} = \mathbf{3\text{ ms}}$$

In binary exponential backoff (with $K = 2$), the maximum value is $2^K - 1 = 2^2 - 1 = 3$, so $R$ is chosen randomly from:
$$\mathbf{R \in \{0, 1, 2, 3\}}$$

Using the standard backoff time formula $T_B = R \times T_p$ (with $T_p = 3\text{ ms}$):

* For $R = 0$: $T_B = 0 \times 3\text{ ms} = \mathbf{0\text{ ms}}$
* For $R = 1$: $T_B = 1 \times 3\text{ ms} = \mathbf{3\text{ ms}}$
* For $R = 2$: $T_B = 2 \times 3\text{ ms} = \mathbf{6\text{ ms}}$
* For $R = 3$: $T_B = 3 \times 3\text{ ms} = \mathbf{9\text{ ms}}$
