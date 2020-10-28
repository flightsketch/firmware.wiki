# FlightSketch BLE Connections

Service:          Nordic UART,      UUID=6E400001-B5A3-F393-E0A9-E50E24DCCA9E

Characteristic:   Nordic UART TX,   UUID=6E400003-B5A3-F393-E0A9-E50E24DCCA9E

# FlightSketch Packet Structure:

Header - 4 bytes

Start Byte -      1 byte, 0xF5
Packet Type -     1 byte
Payload Length -  1 byte
Header Checksum - 1 byte

Payload - 0 or 2 to 256 bytes

Data -     0 to 255 bytes
Checksum - 1 byte


Packets are formed with a header plus an optional data payload.
Command packets do not require data and the payload portion is not included
Checksums are simple sums of bytes, header checksum is sum of 3 header bytes, payload checksum is sum of full header plus data payload.

# Packet types - Tx:

## 0x01 - Live data 
### Header - 0x F5 01 0C 02
### Payload:
* Current Altitude (float - 4bytes)
* Max Altitude (float - 4bytes)
* Current Temp (float - 4bytes)

## 0x02 - Send battery voltage
### Header - 0x F5 02 02 F9
### Payload:
* Battery Voltage in mV (uint16- 2bytes)

## 0x03 - Send file header
### Header - 0x F5 03 04 FC
### Payload:
* File length (uint32 - 4bytes)

## 0x04 - Send data value 
### Header - 0x F5 04 04 FD
### Payload:
* Data Value (float - 4bytes)

## 0x05 - Send end of file
### Header - 0x F5 05 00 FA
### Payload:
* None

## 0x06 - Send status 
### Header - 0x F5 06 01 FC
### Payload:
* Status Byte (char - 1byte)
** Bit 0 - is armed for launch
** Bit 1 - is recording

## 0x07 - Send data long format 
### Header - 0x F5 07 XX XX
### Payload:
* Packet ID (uint32 - 4bytes)
* Data values, variable length array (float - 4bytes)

## 0x08 - Send GPS data 
### Header - 0x F5 08 1E 1B
### Payload:
* Device ID
* Time
* Fix Type
* Num Sats
* Lat
* Lon
* Alt
* Ground Spd
* Vertical Spd
* Heading
* Battery V
* Status Flags
### Optional:
* LoRa RSSI
* LoRa SNR

## 0x09 - Send file header (Alt & accel files)
### Header - 0x F5 09 04 02
### Payload:
* File length (uint32 - 4bytes)

## 0x0A - Send Firmware ID
### Header - 0x F5 0A 04 03
### Payload:
* File length (uint32 - 4bytes)

## 0x0B - Send Continuity
### Header - 0x F5 0B 04 04
### Payload:
* Output 1 Resistance (mOhm) (int16 - 2bytes)
* Output 2 Resistance (mOhm) (int16 - 2bytes)

## 0x0C - Send file header (Sport files)
### Header - 0x F5 0C 04 05
### Payload:
* File length (uint32 - 4bytes)

## 0x0D - Send tilt 
### Header - 0x F5 0D 14 16
### Payload:
* Cosine of tilt estimate (float - 4bytes)
* Quaternion of rotation from vertical (4 floats - 16bytes

## 0x0D - Send deployment settings 
### Header - 0x F5 0E 04 7
### Payload:
* Main deployment altitude (float - 4bytes)


# Packet types - Rx:

## 0xF1 - Arm for launch
### Header - 0x F5 F1 00 E6
### Payload:
* None

## 0xF4 - Start data download
### Header - 0x F5 F4 00 E9
### Payload:
* None

## 0xF5 - Start DFU Mode
### Header - 0x F5 F5 00 EA
### Payload:
* None

## 0xF6 - Power Off
### Header - 0x F5 F6 00 EB
### Payload:
* None

## 0xF7 - Test Ch1 Output
### Header - 0x F5 F7 00 EC
### Payload:
* None

## 0xF8 - Test Ch2 Output
### Header - 0x F5 F8 00 ED
### Payload:
* None

## 0xF9 - Set Main Altitude
### Header - 0x F5 F9 00 EE
### Payload: 
* Main Deployment Altitude (uint16 - 2bytes)

## 0xFA - Cal CH1 Low
### Header - 0x F5 FA 00 EF
### Payload:
* None

## 0xFB - Cal CH2 Low
### Header - 0x F5 FB 00 F0
### Payload:
* None

## 0xFC - Cal CH1 High
### Header - 0x F5 FC 00 F1
### Payload:
* None

## 0xFD - Cal CH2 High
### Header - 0x F5 FD 00 F2
### Payload:
* None

## 0xFD - Set Vertical
### Header - 0x F5 FE 00 F3
### Payload:
* None

