Packets appear periodically.
? 15 minutes, not exact because it's a chain so there are delays
Tx advertises for 1000 ticks. Then transmits packet.
Tx cycles once after packet.

? How long does each advertisement take, are there period
current estimate: < 9 ticks

Protocol will determine the pattern of advertisement

? How much power is consumed
50mA/s

Rx always cycles.
Rx sleeps for 900 ticks, then awakes and listens for advertisement. If it receives the advertisement, it listens for the transmission.


Rx receives if ad was sent after it's awake but before it's asleep

? Rx power consumption
listening for ad: 42mA/ms
listening for packet:


Tx does what Rx does when there's no packet


