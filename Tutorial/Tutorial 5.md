## Part A: Structured

### 1. What are the two main functions of the data link layer?
* **Framing:** Encapsulating network-layer packets into frames and marking frame boundaries via headers/trailers or bit/byte stuffing so the receiver can distinguish individual frames.
* **Error and Flow Control:** Detecting/recovering corrupted or lost frames and regulating transmission speed so a fast sender does not overwhelm a slow receiver, while coordinating shared medium access.

### 2. What is the difference between flow control and error control?
* Flow control manages transmission rate to prevent a fast sender from overflowing a slow receiver's buffer.
* Error control manages data integrity/reliability by detecting corrupted, lost, or duplicated frames and triggering retransmission or error correction.

### 3. Define the type of the following Ethernet destination addresses (unicast, multicast or broadcast address)
#### a. 4A:30:10:21:10:1A
Unicast

#### b. FF:FF:FF:FF:FF:FF
Broadcast

#### c. 47:20:1B:2E:08:EE
Multicast

#### d. 06:01:02:01:2C:4B
Unicast

#### e. 07:01:02:03:04:05
Multicast

### 4. Given the dataword 10100 11110 and the divisor 10111
#### a) Show the generation of the codeword at the sender site using binary division
1. Append four `0`s to the dataword to get `10100111100000` and perform modulo-2 (XOR) division by `10111`:
2. 10100` $\oplus$ `10111` = `00011` (bring down `1, 1, 1` $\rightarrow$ `11111`)
3.  `11111` $\oplus$ `10111` = `01000` (bring down `1` $\rightarrow$ `10001`)
4. `10001` $\oplus$ `10111` = `00110` (bring down `0` $\rightarrow$ `01100` $\rightarrow$ shift & bring `0` $\rightarrow$ `11000`)
5. `11000` $\oplus$ `10111` = `01111` (bring down `0` $\rightarrow$ `11110`)
6. `11110` $\oplus$ `10111` = `01001` (bring down `0` $\rightarrow$ `10010`)
7. `10010` $\oplus$ `10111` = `00101` (bring down `0` $\rightarrow$ `01010`)
8. Remainder (CRC) = **`1010`**
9. Transmitted **codeword** = **`10100111101010`**.

#### b) Show the checking of the codeword at the receiver site assuming no error has occurred.
Dividing `10100111101010` by `10111` yields a remainder of **`0000`**, indicating no error occurred.

#### c) What is the syndrome at the receiver end if the dataword has an error in the 5th bit position counting from the right? Namely: dataword 10100 01110 is received
1. With the 5th data bit flipped, the received codeword is `10100011101010`:
2. `10100` $\oplus$ `10111` = `00011` (bring down `0, 1, 1` $\rightarrow$ `11011`)
3. `11011` $\oplus$ `10111` = `01100` (bring down `1` $\rightarrow$ `11001`)
4. `11001` $\oplus$ `10111` = `01110` (bring down `0` $\rightarrow$ `11100`)
5. `11100` $\oplus$ `10111` = `01011` (bring down `1` $\rightarrow$ `10111`)
6. Syndrome = `0010` (non-zero, so the error is detected).

### 5. What is the maximum effect of a 2-ms burst of noise on data transmitted at the following rates?
#### a. 12 kbps
$$12,000\text{ bits/s} \times 0.002\text{ s} = \mathbf{24\text{ bits}}$$

#### b. 100Mbps
$$100,000,000\text{ bits/s} \times 0.002\text{ s} = \mathbf{200,000\text{ bits}}$$

### 6. What is the polynomial representative of 101110?
$$x^5 + x^3 + x^2 + x$$

### 7. Find the parity bits for the following bit pattern, using two-dimensional parity. Assume even parity. 1010101 1110101 0110101 1010100
| Data Bits | Row Parity Bit |
| --- | --- |
| `1010101` | `0` |
| `1110101` | `1` |
| `0110101` | `0` |
| `1010100` | `1` |
| `1000001` | `0` |

### 8. A system using two-dimensional even parity sends a block of 8 bytes.
#### a. How many redundant bits are sent per block?
$$8\text{ row parity bits} + 8\text{ column parity bits)} = \mathbf{16\text{ redundant bits}}$$

#### b. What is the ratio of useful bits to total bits?
$$\text{Useful bits} = 8 \times 8 = 64\text{ bits}$$

$$\text{Total bits} = 64 + 16 = 80\text{ bits}$$

$$Ratio = \frac{64}{80} = \mathbf{4:5}$$
