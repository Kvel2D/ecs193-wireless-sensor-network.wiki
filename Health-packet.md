Health Packet is used to determine the relay and gateway notes still alive or not.

The print packet format is 
+ packet age, previous node id, packet number, origin node id, reading1, reading 2, reading3, reading4, reading5, reading6
+ 2 bytes,    1 byte,           1 byte,        1 byte,         2 bytes,  2 bytes,   2 bytes,  2 bytes,  2 bytes,  2 bytes

the print packet format must be matched, so the script in the gateway can read the packet.