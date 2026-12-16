## Part A: Structured

### 1. What is the position of the transmission media in the OSI or the Internet model?
Transmission media sit below the Physical Layer in both the OSI model and the TCP/IP model. Rather than being a formal layer itself, the transmission medium is the physical path/channel through which raw bits, encoded as electrical, optical, or electromagnetic signals travel between devices at the Physical layer.

### 2. How do guided media differ from unguided media?
* **Guided Media (Wired/Bounded):** Signals are physically confined and directed along a solid medium from one device to another (e.g., twisted-pair copper cables, coaxial cables, fiber-optic cables). They generally offer higher security against eavesdropping, predictable attenuation, and controlled interference.
* **Unguided Media (Wireless/Unbounded):** Signals propagate through open space/air without a physical conductor guiding them (e.g., radio waves, microwaves, infrared). They support mobility and broadcast/point-to-multipoint coverage more easily, but are more susceptible to environmental interference, multipath fading, and signal interception.

### 3. What is the difference between omnidirectional waves and unidirectional waves?
* **Omnidirectional Waves:** Radiate energy equally in all directions around the transmitting antenna in a horizontal plane or sphere. Because they spread out in all directions, a single transmitter can reach multiple receivers at once, though signal power drops quickly with distance and they are more prone to interference from other transmitters.
* **Unidirectional Waves:** Focus electromagnetic energy into a narrow, concentrated beam in a single direction using directional antennas. They achieve longer range and higher signal strength for a given transmit power with less interference, but require careful alignment between sender and receiver.

### 4. A beam of light moves from one medium to another, less dense medium. The critical angle is 60 degrees. Draw the path of light through both media when the angle of incidence is.
#### a. 40 degree
```text
                       Normal
                         |        /
  Less Dense Medium      |      /  Reflacted ray
                         |    /
                         |  /
  -----------------------+--------------------------------------
                         | \
  Denser Medium          |  \
                         |   \
                         |    \  Incident ray
                         |     \
```

#### b. 60 degree
```text
                       Normal
                         |
  Less Dense Medium      |
                         |
                         |
  -----------------------+=====================================>
                        /|           Refracted ray
  Denser Medium       /  |
                    /    |
                  /      |
  Incident ray  /        |
```

#### c. 80 degree
```text
                       Normal
                         |
  Less Dense Medium      |
                         |
                         |
  -----------------------+---------------------------------------
                      .  |  .
  Denser Medium     .    |    .
                  .      |      .
                .        |        .
              /          |          \
  Incident ray           |           Reflected ray
```

### 5. What is the significance of the twisting in twisted-pair cable?
Twisting the two insulated copper wires of a pair together helps cancel out electromagnetic interference from external sources and crosstalk from adjacent wire pairs. Because both wires run closely together and alternate positions along the length of the cable, external noise induces nearly equal voltages in both conductors; when the receiver takes the differential signal between the two wires, that common interference largely cancels out. Varying twist rates across pairs inside a cable further reduces pair-to-pair crosstalk.

### 6. Discuss the advantages and disadvantages of Optical Fiber.
* **Advantages:**
    * Very high bandwidth and data rates over long distances with low signal attenuation
    * Immunity to electromagnetic interference and radio-frequency interference because it uses light rather than electrical currents.
    * Lightweight, thin, and compact compared to heavy copper bundles, making it well-suited for long-haul backbones and tight conduits.
    * Better security because tapping a fiber without disrupting the optical signal is difficult compared to wiretapping copper.

* **Disadvantages:**
    **Higher cost for optical transceivers, splicing/termination equipment, and specialized installation.
    * Glass fibers can break or suffer high attenuation loss if bent too sharply or handled roughly.
    * Requires precision alignment, fusion splicing, or specialized connectors and test gear.

### 7. Calculate the bandwidth of the light for the following wavelength ranges (assume a propagation speed of 2x108 m/sec).
#### a. 1000 to 1200 nm
$$\lambda_1 = 1000\text{ nm} = 1000 \times 10^{-9}\text{ m} = 1.0 \times 10^{-6}\text{ m}$$

$$\lambda_2 = 1200\text{ nm} = 1200 \times 10^{-9}\text{ m} = 1.2 \times 10^{-6}\text{ m}$$

$$f_1 = \frac{2 \times 10^8}{1.0 \times 10^{-6}} = 2.00 \times 10^{14}\text{ Hz} \quad (200\text{ THz})$$

$$f_2 = \frac{2 \times 10^8}{1.2 \times 10^{-6}} \approx 1.67 \times 10^{14}\text{ Hz} \quad (166.67\text{ THz})$$

$$\text{Bandwidth} = f_1 - f_2 = (2.00 - 1.67) \times 10^{14} = \mathbf{3.33 \times 10^{13}\text{ Hz}} \quad (\text{or } \mathbf{33.33\text{ THz}})$$

#### b. 1000 to 1400 nm
$$\lambda_1 = 1000\text{ nm} = 1.0 \times 10^{-6}\text{ m}$$

$$\lambda_2 = 1400\text{ nm} = 1400 \times 10^{-9}\text{ m} = 1.4 \times 10^{-6}\text{ m}$$

$$f_1 = \frac{2 \times 10^8}{1.0 \times 10^{-6}} = 2.00 \times 10^{14}\text{ Hz} \quad (200\text{ THz})$$

$$f_2 = \frac{2 \times 10^8}{1.4 \times 10^{-6}} \approx 1.43 \times 10^{14}\text{ Hz} \quad (142.86\text{ THz})$$

$$\text{Bandwidth} = f_1 - f_2 = (2.00 - 1.43) \times 10^{14} = \mathbf{5.71 \times 10^{13}\text{ Hz}} \quad (\text{or } \mathbf{57.14\text{ THz}})$$

### 8. A light signal is travelling through a fiber. What is the delay in the signal if the length of the fiber-optic cable is 10m, and 1km (assume a propagation speed of 2x108 m/sec)?
* **For $10\text{ m}$:**
$$t = \frac{10\text{ m}}{2 \times 10^8\text{ m/s}} = 5 \times 10^{-8}\text{ s} = \mathbf{50\text{ ns}}$$


* **For $1\text{ km}$ ($1000\text{ m}$):**
$$t = \frac{1000\text{ m}}{2 \times 10^8\text{ m/s}} = 5 \times 10^{-6}\text{ s} = \mathbf{5\,\mu\text{s}} \quad (\text{or } \mathbf{5000\text{ ns}})$$
￼