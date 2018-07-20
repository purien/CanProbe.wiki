# CanProbe Wiki
CanProbe is an open arduino software for scanning CAN Bus.

https://github.com/purien/CanProbe/blob/master/can_03_public.ino

The low cost can probe (about 30$) comprises the following components:
- An Arduino Mega2560;
- An MCP2515 board (CAN probe);
- An OBDII plug.

![CanProbe](https://github.com/purien/CanProbe/blob/master/canprobe.jpg)

Communication with PC are done through USB-Serial, 115200 bauds, 1 stop, no parity

# Working modes
Three working modes (default = scan), set via the serial link
- scan, dump CAN packets according to CanId filter (if any)
- diff, dump differential CAN packets, according to CanId filter (if any)
- send, injection of CAN packets

# Main commands (over serial link)

## iddle mode
- empty_line CrLf

In the iddle mode the _CanProbe_ is waiting for a command.
## scan mode
- scan CrLf

A can packet is displayed according to the following format:

CanId Length (data Length) Data (up to 8 bytes) delay_from_previous_packet localtime

CanId may be selected by list (see the filter command)

Example: 2C1 8 08 FE EE 08 CB B7 00 49 5 13613 CrLf

CanId= 2C1, Length=8 Data: b1=08 b2=FE b3=EE b4=08 b5=CB b6=B7 b7=00 b8=49 delay=5 ms localtime=13613 ms
## diff mode
- diff CrLf

The diff mode only displays packets different from the previous ones (and with the same CanId)

A can packet is displayed according to the following format:

CanId Length Data (up to 8 bytes) delay_from_previous_packet localtime

## injection mode
- send CanId Length Data Mask UseCRC

A CAN packet is sent triggered by the reception of a packet whose can identifier is equal to _CanId_

The length of the incoming packet is checked, and MUST be equal to _Length_ parameter

Mask is the list of data bytes to be modified (b1,b2,...,bLength)

Mask=0x01 =>byte 1, Mask=0x02 =>byte 2, Mask=0x04 =>byte 3,..., Mask=0x80 =>byte 8

UseCRC is either 0 (No CRC) or 1 (is a proprietary CRC is used)
# filter
- filter CanId1...CanIdn CrLf
- filter off

This command sets a list of CANId filters, or cancels the filter option.

Example: filter 1C4 1C2 0B4 CrLf
Example: filter off CrLf

# mask  
- mask mask1...maskn CrLf

This command sets a list of filter masks

Mask is the ordered list of data bytes to be considered (b1,b2,...,b8)

Mask=0x01 =>byte 1, Mask=0x02 =>byte 2, Mask=0x04 =>byte 3,..., Mask=0x80 =>byte 8

Example: mask FF 01 8E CrLf

FF: All data bits are taken into account
01: Only data bit b1 is taken into account
8E: Data bits b8,b4,b3,b2 are taken into account

# can
- can CanId Len Data CrLf

This command sends a CAN packet.

# iso
- iso CanIdReq CanIdResp Len Data CrlF

This command sends an ISO-TP packet (in Iddle mode only), and waits for the response.

# CanProbe device

![CanProbe Device](https://github.com/purien/CanProbe/blob/master/canprobedevice.jpg)

