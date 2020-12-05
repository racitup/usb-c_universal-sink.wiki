# USB Power Delivery (PD)
The PD 2.0 & 3.0 specs build on top of USB Type-C and USB3.1 specs. PD 3.0 is a backward compatible development of 2.0.
PD 1.0 was built on top of USB 2.0 and is a development of BC 1.2 and is disregarded here.

## Physical Layer
Single-wire half-duplex with collision avoidance on a single CC pin.
Transmit order is lsb first and lsB first.

## Data Link Layer

Frame structure:
 - Preamble
 - Start of Packet (SOP)
 - Payload (Message Header & Data)
 - CRC
 - End of Packet (EOP)

#### Preamble (not encoded)

Receiver clock recovery from the preamble

Start with 0bit, ends with 1bit, 64bits long, alternating

#### SOP

Four K-codes (see below): Sync-1, Sync-1, Sync-1, Sync-2

#### CRC

Biphase Mark Coding (BMC) calculated AFTER coding as below, hence can be validated before decoding. BMC is calculated on everything including preamble

#### 4b5b Coding

Except preamble, everything (including CRC) is encoded with 4b5b code: 4 data bits are coded as 5bit symbols on the wire

Code table including special symbols (K-codes) and invalid symbols are on page 69 of PD3.0 and below

Table 5-1 4b5b Symbol Encoding
| Name | 4b Symbol | 5b Symbol | Description |
|--|--|--|--|
| 0 | 0000 | 11110 | hex data 0 |
| 1 | 0001 | 01001 | hex data 1 |
| 2 | 0010 | 10100 | hex data 2 |
| 3 | 0011 | 10101 | hex data 3 |
| 4 | 0100 | 01010 | hex data 4 |
| 5 | 0101 | 01011 | hex data 5 |
| 6 | 0110 | 01110 | hex data 6 |
| 7 | 0111 | 01111 | hex data 7 |
| 8 | 1000 | 10010 | hex data 8 |
| 9 | 1001 | 10011 | hex data 9 |
| A | 1010 | 10110 | hex data A |
| B | 1011 | 10111 | hex data B |
| C | 1100 | 11010 | hex data C |
| D | 1101 | 11011 | hex data D |
| E | 1110 | 11100 | hex data E |
| F | 1111 | 11101 | hex data F |
| Sync-1 | K-code | 11000 | Startsynch #1 |
| Sync-2 | K-code | 10001 | Startsynch #2 |
| RST-1 | K-code | 00111 | Hard Reset #1 |
| RST-2 | K-code | 11001 | Hard Reset #2 |
| EOP | K-code | 01101 | End of Packet |
| Reserved | Error | 00000 | Shall Not be used |
| Reserved | Error | 00001 | Shall Not be used |
| Reserved | Error | 00010 | Shall Not be used |
| Reserved | Error | 00011 | Shall Not be used |
| Reserved | Error | 00100 | Shall Not be used |
| Reserved | Error | 00101 | Shall Not be used |
| Sync-3 | K-code | 00110 | Startsynch #3 |
| Reserved | Error | 01000 | Shall Not be used |
| Reserved | Error | 01100 | Shall Not be used |
| Reserved | Error | 10000 | Shall Not be used |
| Reserved | Error | 11111 | Shall Not be used |

#### Special Messages / Ordered Sets

Are constructed from fixed sequences of FOUR K-codes:

 - Cable Reset
 - Hard Reset
 - SOP
 - SOP'
 - SOP'_Debug
 - SOP''
 - SOP''_Debug

MAY accept a single corrupt K-code in an ordered set, more than that is invalid

## Protocol Layer

## Citations
* [Overview - ST Presentation](https://github.com/st-one/X-CUBE-USB-PD/blob/master/Docs/Presentation%20USB%20Type-C%20and%20Power%20Delivery%20firmware%20solution%20based%20on%20STM32F0%20v1.1.0%20-%20en.x-cube-usb-pd.pdf)
* [More detail - ST library user manual](https://github.com/st-one/X-CUBE-USB-PD/blob/master/Docs/User%20manual%20UM2063%20STM32%20USB-PD%20software%20expansion%20for%20STM32Cube%20v2.0%20-%20en.DM00288897.pdf)
