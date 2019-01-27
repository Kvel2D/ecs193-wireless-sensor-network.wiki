## Node 0

Node 0 gets a packet every 15 minutes.

When there's a packet to transmit, Node 0 goes into transmission mode, where it sleeps, wakes up, transmits the packet, tries to receive acknowledgement, then sleeps for a random amount and repeats the cycle.

## Node 1

Node 1 sleeps, wakes up and tries to receive a packet from Node 0. If it receives a packet, it sends back an acknowledgement, otherwise it sleeps for a random duration and repeats the cycle.

The durations of transmissions are not set but for now let it be 10 ticks(ms) for any kind of transmission.

A node receives a transmission(packet or acknowledgement) successfully if it is awake when the transmission starts.

Nodes push back sleep(extend the awake time) if they get a transmission to get the full transmission.


## Complications

These two nodes are not in a vacuum and part of the chain of nodes that alternating transmission and receiving of packets. In the real world Node 0 would need to receive a packet from Node -1, which can take variable amount of time.
Similarly, Node 1 needs to pass the packet up the chain to Node 2, which also takes an unknown amount of time.

Also, because Node 0 and Node 1 are not doing all of the work that they need to do in reality(passing up the chain), their awake times will be less than they should be.

There might be a need for a "frame" which caps the amount of actions a node can do. For example if a frame is 1 second and a Node is done with transmission early, it doesn't do anything until the second completes.
Might be possible to instantly switch to required mode of operation.

## Inputs

The range and distribution of random sleep timers, which can also be different depending on if the Node is transmitting or receiving.

## Outputs

Total awake time of each node, ratio to the total time of the simulation.
