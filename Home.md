# Welcome to the 8C8T8R-Radio wiki!
# Update in progress

The 8C8T8R Radio realizes a complete remote radiohead(RRH) solution for Arria 10 FPGA family. Key technical features for 8C8T8R Radio includes

* Operating Frequency Fmax of 491.52MHz.
* Number of Antenna carriers are 8 AxC/Per Antenna.
* Supports 8 Antenna.
* Supports LTE Frequency Band for 20 MHz
* Supports Normal Cell Configuration with maximum Bandwidth of 80MHz. (Note - 4 carriers of 20 MHz can be fit in to the 80MHz instantaneous bandwidth and another 4 carriers are overlapped so as to analyze the design for maximum resource usage).

Basic building blocks for 8C8T8R and description is as follows

![Blocks](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/8c8t_downlink_blocks.jpg)

Please refer following table for acronyms.

![acronyms](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/acronyms.png)

# System Overview

Complete 8C8T8R Radio consist of downlink and uplink line up. Downlink 8C8T is implemented by replication of 8C4T modules and uplink 8C8R is implemented by two 8C4R modules. Following section briefs both downlink and uplink architecture. The DUC and DDC architectures are implemented using DSP Builder.

## Downlink Architecture

DUC architecture includes following sub modules.

* Up Conversion and Channel filtering
* Complex Mixer
* Blind CFR
* DPD
* Summer and Flexible Mapper

Following figure depicts Downlink 8C8T architecture.

![Block Diagram](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/8c8t_downlink_architecture.jpg)

### Up Conversion and Channel Filtering

DUC block performs upconversion of baseband signal. DUC is implemented as Lower DUC, Upper DUC stage 1 and Upper DUC Stage 2. Following diagram explains LDUC architecture.

![LDUC](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/lduc.png)

Channel filter is designed so as to operate at 30.72MSPS. Channel filter in DUC is 87 tap single rate FIR filter. The data rate at which it operates is at 30.72Msps. The input data is I and Q multiplexed and the data arrives for every 16 clocks of 491.52 MHz clock cycle. Please refer the following diagram for **HDUC Stage 1**

![HDUC Stage 1](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/hduc1.png)

HDUC Stage 2 is depicted below. Channel filter in HDUC Stage 2 has a tap count of 15 whereas tap count for HDUC Stage 1 is 17.

![HDUC Stage 2](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/hduc2.png)

The output of every filter is followed by a Scale block that provides Rounding and saturation along with Gain control.

### Complex Mixer

Complex mixer operates at 122.88MSPS. Complex mixer includes NCO and followed by a summer module.

![Complex Mixer](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/complex_mixer.png)

This function can frequency shift a data stream in a digital up converter, where The Complex Mixer block multiplies a complex input stream by a synchronized complex data stream, sample by sample. Complex Mixer performs element-by-element multiplication on n channels and m frequencies. The incoming base band signal I and Q data is frequency shifted and distributed along the available instantaneous bandwidth.

### NCO

NCO Operates at 122.88 MSPS. Based on the number of careers NCO will generate the complex signals. Numerically controlled oscillator (NCO) or digitally controlled oscillator (DCO) is an electronic system for synthesizing a range of frequencies from a fixed time base. NCOs are useful when a continuous phase sinusoidal signal with variable frequency is required, such as when receiving the signal from a NCO-based transmitter in a communications system. The NCO block uses an octant-based algorithm with trigonometric interpolation.

### Summer

Summer adds all In-phase and Quadrature Components. So all the 8 carriers are summed up and at the output we will have only one carrier per antenna.

### Blind CFR

The CFR algorithm in Blind CFR detects the peaks by comparing the modulated signal amplitude against a threshold user-defined value. The peak detection triggers the cancellation pulse allocation, which computes the difference between the signal peak and the peak threshold value. Based on this difference, a scaling factor is calculated. In turn a cancellation Sinc pulse is generated based on the scaling factor. Finally, the subtraction of the generated cancellation pulse from the incoming time-aligned signal suppresses the peak value.

### DPD

The DPD forward path implementation is basically a FIR structure, where each tap represents a memory term in the DPD model. Each tap consists of a complex multiplier that multiplies the transmit data to a coefficient. A single Look Up Table (LUT) associated to each memory term stores the coefficients. The address generator block calculates the input data magnitude and uses it as an index value to map and access the LUT elements, which are indexed according to the dynamic range of the input.

## Uplink Architecture

Two 8C4R modules are used to implement 8C8R uplink complete line up. Each 8C4R is made up of four 8C1Rs. Block diagram for 8C8R uplink is given below

![Uplink](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/8c8r_uplink_architecture.jpg)

The DDC Architecture includes the following modules

* Baseband shifting Module
* Complex Mixer Module
* Down Converter & channel filter Module

### Baseband Shifting Module

Real NCO Mixer shifts the Intermediate Frequency(IF) signal into baseband frequency. IF of this mixer is 81.92 MHz. The Real Mixer block performs a real by complex multiply on streams of data. This function creates quadrature data from an antenna input, where the real data is the antenna data and the complex data is the cosine and sine data provided by an NCO. The Mixer block multiplies a real input stream by a synchronized complex data stream, sample by sample.

### Complex Mixer Module

Complex Mixer operates at 122.88MSps. Based on the number of carriers the corresponding number of frequency words are multiplied with the input signal.

![DDC Mixer](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/ddc_mixer.png)

This function can frequency shift a data stream in a digital down converter by multiplying the received signal by NCO generated frequencies. In the Uplink side, complex mixer does the reverse operation of that done in the downlink side. Here the incoming signal data of different channels will be distributed along the instantaneous bandwidth. Complex Mixer with NCO tuning, frequency shifts the data from all channels to the center frequency and aligns. The Mixer stage output is again down converted by decimating filters and after down conversion, these signals are fed to the channel filter stage.

### Down Converter Module

Each carrier recovered from the Mixer undergoes further down conversion in Down Converter & channel filter Module. Digital Down converter has been implemented for all AxC. It down converts the data rate from 491.52Msps to 30.72Msps. Based on the signal bandwidth, option to bypass the subsequent filter stages are provided. A Scaling, round, saturation and Gain block is added after each filter. Downconverter module is implemented as HDDC and LDDC stages. Please refer following block diagrams.

### HDDC

![HDDC](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/hddc.png)

### LDDC

![LDDC](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/lddc.png)

## Tools and Tool versions used in developing this design

* Quartus II 15.1 Build 185
* DSPBA 15.0

## Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10, 10AS066N2F40I1SGES is

| Resource | Resource usage |
| --------------------- | --------------------- |
| M20K | 596 |
| Memory LAB | 4,107 |
| Variable Precision DSP Blocks | 1,284 |
| Logic LAB | 19,889 |
| Total LAB | 23,996 |
| Combinational ALUT usage | 173,121 |
| Memory ALUT usage | 61,269 |
| Total MLAB memory bits | 671,123 |
| Total Block memory bits | 6,615,092 |
| Total Block memory implementation bits | 6,133,120 |
| Total HSSI RX channels | 18 |
| Total HSSI TX channels | 18 |
| Total PLLs | 31 |

## FMAX

| Clock domains | Fmax(MHz) | Target frequency |
| ------------------ | ------------------ | ------------------ |
| 8C8T8R | 500MHz | 491.52 MHz |

## System Integration

![System Integration](https://github.com/OpenSourceRemoteRadio/8C8T8R-Radio/blob/master/doc/images/8c8t8r_system_integration.jpg)

8C8T8R- Radio can be plugged in a system as shown above. Baseband signal data along with valid and channel information is injected to FPGA through MSGDMA. Data, valid and channel signals are aligned and sent to Downlink 8C4T line up. Baseband signal injected is upconverted and processed for transmission. Upconverted output signal from downlink module is looped back to the Uplink 8C4R module. Uplink module down converts the received RF signal to baseband signal. Output data from the Uplink 8C4R module is transferred to HPS through MSGDMA. Further validation could be done in ARM.








