## Week 1

1. In a data communication system, the five components are ***sender***, ***message***, receiver, transmission medium, and protocol.
2. The three key characteristics that determine communication effectiveness are ***delivery***, ***accuracy***, and timeliness.
3. The three data flow types are ***simplex***, half-duplex, and full-duplex.
4. In a network topology, the four basic types are ***mesh***, ***star***, bus, and ring.
5. A network must meet three key criteria: performance, ***reliabilty***, and ***security***.
6. The three categories of networks based on size and coverage are ***LAN***, ***MAN***, and ***WAN***.
7. In the OSI model, there are ***7*** layers, while in the TCP/IP model, there are typically ***5*** layers.
8. A protocol defines the rules of communication, including syntax, semantics, and ***timing***.
9. The two types of standards are ***de facto*** (adopted by common use) and ***de jure*** (approved by official bodies).
10. In encapsulation, data at the transport layer is called a ***segment (TCP) or user datagram (UDP)***, at the network layer a ***datagram***, and at the data link layer a ***frame***.

## Week 2

1. Analog data refers to information that is ***continuous*** whereas digital data refers to information that has ***discrete*** states.
2. A ***periodic*** signal repeats its pattern over time, while a ***nonperiodic*** signal does not exhibit a repeating cycle.
3. A sine wave is defined by three characteristics: amplitude, frequency, and ***phase***
4. Frequency is measured in ***Hertz (Hz*** and is the number of cycles that occur per second.
5. The formula that shows the relationship between period and frequency is f = 1 / ***T***.
6. The bandwidth of a composite signal is calculated as the difference between the ***highest*** and ***lowest*** frequencies.
7. A digital signal's data rate is measured in bits per second (bps) and is referred to as the ***bit rate***.
8. Attenuation refers to the loss of ***energy*** as a signal travels through a medium.
9. The three major causes of transmission impairment are attenuation, distortion, and ***noise***.
10. Latency is made up of four components: propagation time, transmission time, queuing time, and ***processing delay***.

## Week 3

1. Transmission media are controlled directly by the ***physical*** layer and are sometimes referred to as belonging to layer zero.
2. Guided media include twisted-pair, coaxial cable, and ***fiber-optic*** cable.
3. In twisted-pair cable, twisting the wires helps reduce the effect of ***electromagnetic interference*** and maintain balance.
4. Coaxial cable carries signals of ***higher*** frequency ranges compared to twisted-pair cable.
5. In optical fiber, a glass or plastic core is surrounded by a ***cladding*** that reflects the light back into the core.
6. Wireless transmission includes three main categories: radio waves, microwaves, and ***infrared***.
7. A frame is the data-link layer unit that encapsulates a network-layer ***datagram*** before transmission.
8. In link-layer addressing, a unicast address represents one-to-***one*** communication.
9. A link-layer broadcast address in Ethernet consists of all ***ones*** in hexadecimal form.
10. The protocol responsible for mapping an IP address to a link-layer (MAC) address is the ***Address Resolution*** protocol.

## Week 4

1. A ***single***-bit error means only 1 bit is changed, while a **burst** error means 2 or more bits are changed.
2. To detect or correct errors, we add extra bits called ***redundant*** bits to the transmitted data.
3. Error ***detection*** only checks if an error happened, while error ***correction*** must locate and fix the corrupted bits.
4. In block coding, a dataword of k bits is mapped into a codeword of ***n*** bits.
5. The Hamming distance is the number of ***differing*** bit positions between two codewords.
6. A receiver detects an error when the received codeword is not in the list of valid ***codewords***.
7. CRC uses ***modulo***-2 division to generate a remainder appended to the dataword.
8. In the checksum method, the receiver accepts the message only if the final ***checksum*** equals all zeros.
9. Interleaving rearranges data so that ***burst*** errors become spread-out errors.
10. In compounding, a low-resolution ***redundant*** copy of each packet is combined with the next packet.

## Week 5

1. The two main responsibilities of the data link layer are ***flow*** control and ***error*** control.
2. Flow control ensures that the ***receiving*** device does not get overwhelmed by too many incoming frames.
3. Error control in the data link layer is implemented using Automatic Repeat Request (***ARQ***).
4. In Stop-and-Wait ARQ, both data frames and ACK frames are numbered alternately ***0*** and ***1***.
5. In Stop-and-Wait ARQ, the sender keeps a copy of the last frame until an ***acknowledgment (ACK)*** is received.
6. In case of a lost or damaged frame, the receiver simply ***discards*** the frame and sends no ACK.
7. In bidirectional transmission, combining data and ACK into one frame is known as ***piggybacking***.
8. In HDLC, the flag field uses the 8-bit pattern ***01111110*** to mark the start and end of a frame.
9. HDLC uses bit ***stuffing*** to prevent the flag pattern from accidentally appearing inside the data field.
10. Every HDLC frame contains a Frame Check Sequence (FCS) field that carries a ***CRC*** code used for error detection.

## Week 6

1. When multiple nodes share a common link, we need a ***multiple*** access protocol to coordinate access to the medium.
2. All multiple access protocols belong to a sublayer of the data link layer called ***Media*** Access Control (MAC).
3. In random access protocols, stations do not have assigned control; instead they ***compete*** with one another to access the medium.
4. ALOHA has no carrier sensing and therefore suffers from potential ***collision*** when two stations send at the same time.
5. CSMA reduces collisions by requiring each station to first ***listen to*** the medium before transmitting.
6. In CSMA, the vulnerable time is equal to the ***propagation*** delay, the time needed for a signal to travel across the medium.
7. CSMA/CD improves CSMA by adding a procedure for collision ***detection***, allowing stations to stop transmitting when a collision occurs.
8. CSMA/CA avoids collisions by using an interframe space (IFS) and a random ***backoff*** window before sending.
9. In controlled access protocols such as polling, a ***primary*** station controls which secondary device is allowed to send.
10. In token passing, a station may send data only when it receives a special frame called a ***token***.
