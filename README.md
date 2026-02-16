<!-- Please do not change this html logo with link -->

<a target="_blank" href="https://www.microchip.com/" id="top-of-page">
   <picture>
      <source media="(prefers-color-scheme: light)" srcset="images/mchp_logo_light.png" width="350">
      <source media="(prefers-color-scheme: dark)" srcset="images/mchp_logo_dark.png" width="350">
      <img alt="Microchip Technologies Inc." src="https://www.microchip.com/content/experience-fragments/mchp/en_us/site/header/master/_jcr_content/root/responsivegrid/header/logo.coreimg.100.300.png/1605828081463/microchip.png">
   </picture>
</a>

# Spectrum Analyzer Using the PIC16F13276 Microcontroller With MCC Melody

This repository contains an MPLAB® X project that implements a Fast Fourier Transform (FFT) spectrum analyzer using the PIC16F13276 microcontroller. The audio input is provided through a cable jack and the frequency spectrum result is displayed on a 16x16 WS2812 LED matrix. The application translates the messages sent by the Serial Peripheral Interface (SPI) into ones intelligible by WS2812 using a Configurable Logic Block (CLB) peripheral.





## Related Documentation

More details and code examples on the PIC16F13276 can be found at the following links:

- [PIC16F13276 Product Page](https://www.microchip.com/en-us/product/PIC16F13276?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC16F13276&utm_content=pic16f13276-spectrum-analyzer-mplab-mcc-github&utm_bu=MCU08)
- [PIC16F13276 Code Examples on Discover](https://mplab-discover.microchip.com/v2?dsl=PIC16F13276)
- [PIC16F13276 Code Examples on GitHub](https://github.com/microchip-pic-avr-examples/?q=PIC16F13276)
- [WS2818 Data Sheet](https://cdn-shop.adafruit.com/datasheets/WS2812.pdf)



## Software Used

- [MPLAB® X IDE v6.30 or newer](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC16F13276&utm_content=pic16f13276-spectrum-analyzer-mplab-mcc-github&utm_bu=MCU08) or [MPLAB® Tools for VS Code®](https://www.microchip.com/en-us/tools-resources/develop/mplab-tools-vs-code?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC16F13276&utm_content=pic16f13276-spectrum-analyzer-mplab-mcc-github&utm_bu=MCU08)
- [MPLAB XC8 v3.10 or newer](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC16F13276&utm_content=pic16f13276-spectrum-analyzer-mplab-mcc-github&utm_bu=MCU08)
- [PIC16F1xxxx_DFP v1.29.444 or newer](https://packs.download.microchip.com/)


## Hardware Used

- The [PIC16F13276 Curiosity Nano Development board](https://www.microchip.com/en-us/development-tool/EV18Z11A?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC16F13276&utm_content=pic16f13276-spectrum-analyzer-mplab-mcc-github&utm_bu=MCU08) below is used as a test platform:
  <br><img src="images/pic16f13276-cnano.png" width="500"> 
  

- [Curiosity Nano Explorer board:](https://www.microchip.com/en-us/development-tool/EV58G97A?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC16F13276&utm_content=pic16f13276-spectrum-analyzer-mplab-mcc-github&utm_bu=MCU08) 
  <br><img src="images/curiosity-nano-explorer.png" width="500">  

- Audio Jack Module:
  <br><img src="images/jack_modul.png" width="300">  

- WS2812 LED Matrix 16x16:
  <br><img src="images/ws2812_16x16.png" width="400">





## Operation

To program the Curiosity Nano board with this MPLAB X project, follow the steps provided in the [How to Program the Curiosity Nano Board](#how-to-program-the-curiosity-nano-board) section.
<br>

## Concept

The FFT is a method to decompose a signal into its frequency components. The spectrum frequency is computed using a 16-bit FFT implementation. FFT computes the frequency spectrum using 64 samples from the Analog-to-Digital Converter (ADC) as input and returns 32 complex numbers as output. To be correctly displayed, it is necessary to calculate the absolute values of the complex numbers from their real and imaginary components. The `fix_fft` library, ported to PIC® by Simon Inns, is used for the FFT implementation. More details about the `fix_fft` library are available in the [Real-Time Audio Spectrum Analyser Project](https://www.waitingforfriday.com/?p=325).


 The final 32 values are grouped into 16 intervals corresponding to the 16 bars graph on the matrix. The amplitude values are mapped between 0 and 160. The peak value of 160 was determined experimentally by configuring the Universal Asynchronous Receiver-Transmitter (UART) peripheral to see the values obtained from several tests.

The audio signal from the cable jack is provided through the Curiosity Nano Explorer microphone amplifier (`AMP_IN input`), configured for the unity gain. The `J206` jumper from the `MIC CIRCUIT` must be OFF when connecting to the audio signal. 
<br><img src="images/schematic_amp_in_input.png" width="400">

The ADC converts the audio signal into digital samples with a sample rate controlled by Timer1 (TMR1). In this code example, the TMR1 period is configured to 25 μs (40 kHz), resulting in a 20-kHz maximum frequency that can be analyzed using the FFT algorithm.


## Display Matrix

The Frequency Spectrum is displayed on a 16x16 WS2812 LED matrix. The CLB can control and manipulate the transmitted data through the SPI and transform it into equivalent WS2812 data. The figure below shows the implemented solution.
<br><img src="images/mcc_clb_circuit.png" width="800">

More details about this implementation are provided in the [_SPI to WS2812 — Use Case for CLB Using the PIC16F13276 Microcontroller with MCC Melody_](https://github.com/microchip-pic-avr-examples/pic16f13276-spi-ws2812-mplab-mcc/tree/main).


## Setup 

The following peripheral and clock configurations are set up using MPLAB® Code Configurator (MCC) Melody for the PIC16F13276:

1. Configurations Bits:
    - CONFIG1:
        - External Oscillator Selection bits: Oscillator not enabled
        - Reset Oscillator Selection bits: HFINTOSC (1 MHz)
        <br><img src="images/mcc_config_bits_1.png" width="400">
    - CONFIG2:
        - Brown-out Reset Enable bits: Brown-out Reset disabled
        <br><img src="images/mcc_config_bits_2.png" width="400">
    - CONFIG3:
        - WDT Operating Mode bits: WDT disabled, SEN is ignored
        <br><img src="images/mcc_config_bits_3.png" width="400">

2. Clock Control:
    - Clock Source: HFINTOSC
    - HF Internal Clock: 32_MHz
    - Clock Divider: 1
    <br><img src="images/mcc_clock_control.png" width="400">

3. CLB Synthesizer Library:
    - Clock Divider: Divide clock source by 4
    - Clock Selection: HFINTOSC
    <br><img src="images/mcc_clb_library.png" width="400"> 


4. CLB1:
    - Enable CLB: Enabled
    - Generate ISR: Disabled
    <br><img src="images/mcc_clb.png" width="400"> 

5. MSSP1 (SPI):
     - Custom Name: SPI1_Host
     - Mode: Host
     - SPI Mode: Mode 1
     - Clock Source Selection: FOSC/4_SSPxADD
     - SPI Clock Frequency (Hz): 800000
     - Interrupt Driven: Disabled
       <br><img src="images/mcc_mssp_spi_config.png" width="400"> 

6. TMR1:
    - Timer Enable: Enabled
    - Clock Source: FOSC
    - Prescaler: 1:1
    - Timer Count Editor Enable: Disabled
    - Requested Period: 25 μs
    - TMR Interrupt Enable: Enabled 
    <br><img src="images/mcc_tmr1_1.png" width="400"> 
    <br><img src="images/mcc_tmr1_2.png" width="400"> 

7. ADC:
    - TMR Dependency Selector: Timer1
    - Enable ADC: Enabled
    - Result Alignment: Right
    - Positive Input Channel: ANB2
    - Auto-conversion Trigger Source: TMR1
    - Clock Source: FOSC
    - Clock Divider: FOSC/32
    - Conversion Done Interrupt Enable: Enabled  
    <br><img src="images/mcc_adc_1.png" width="400"> 
    <br><img src="images/mcc_adc_2.png" width="400">  

8. CRC:
    - Auto-configured by the CLB

9. Pin Grid View:
   - CLBPPSOUT0: RB4 (CLBSWIN0)
   - CLBPPSOUT1: RB5 (SDO)
   - CLBPPSOUT2: RB6 (SCK)
   - CLBPPSOUT7: RA6 (SPI_to_WS2812 out)
   - ANx: RB2 (Used for ADCC sample acquisition)
    <br><img src="images/mcc_pin_grid_view.png" width="500"> 
<br>

The following table shows the setup connections:

|     **Pin**      |  **Connection**   |  **Other**                   | 
| :-------:        | :-------:         | :-------:                    | 
|   AMP IN         | Jack output       |    On-board jumper OFF       | 
|   RB2            | MIC OUT           |    On-board jumper ON        | 
|   RA6            | SPI_to_WS2812 out | WS2812 input data in matrix  |   
|                  |                   |                              |


The figure below shows the schematic of the assembly.
<br><img src="images/spectrum_analyzer_schematic.png" width="800"> 

<b>Note:</b> The WS2812 matrix must be externally powered up due to higher power consumption.


## Demo

<br><img src="images/demo.gif" width="500"> 

<br>

## Summary

This example demonstrates how to implement an FFT spectrum analyzer using the PIC16F13276 microcontroller. The 16-band frequency spectrum is displayed on a WS2812 LED matrix using CLB.
<br>

##  How to Program the Curiosity Nano Board

This chapter demonstrates how to use the MPLAB X IDE to program a PIC® device with an `Example_Project.X`. This is applicable to other projects, too.

1.  Connect the board to the PC.

2.  Open the `Example_Project.X` project in MPLAB X IDE.

3.  Set the `Example_Project.X` project as main project.
    <br>Right click the project in the **Projects** tab and click **Set as Main Project**.
    <br><img src="images/Program_Set_as_Main_Project.png" width="600">

4.  Clean and build the `Example_Project.X` project.
    <br>Right click the `Example_Project.X` project and select **Clean and Build**.
    <br><img src="images/Program_Clean_and_Build.png" width="600">

5.  Select **PICxxxxx Curiosity Nano** under the Connected Hardware Tool section of the project settings:
    <br>Right click the project and click **Properties**.
    <br>Click the arrow under the Connected Hardware Tool.
    <br>Select PICxxxxx Curiosity Nano (click the SN), click **Apply** and then click **OK**:
    <br><img src="images/Program_Tool_Selection.png" width="600">

6.  Program the project to the board.
    <br>Right click the project and click **Make and Program Device**.
    <br><img src="images/Program_Make_and_Program_Device.png" width="600">

<br>

- - - 
## Menu
- [Back to Top](#spectrum-analyzer-using-the-pic16f13276-microcontroller-with-mcc-melody)
- [Back to Related Documentation](#related-documentation)
- [Back to Software Used](#software-used)
- [Back to Hardware Used](#hardware-used)
- [Back to Operation](#operation)
- [Back to Concept](#concept)
- [Back to Display Matrix](#display-matrix)
- [Back to Setup](#setup)
- [Back to Demo](#demo)
- [Back to Summary](#summary)
- [Back to How to Program the Curiosity Nano Board](#how-to-program-the-curiosity-nano-board)