### Serial
Print to Serial without anything reading the Serial is bad, causes Arduino to work incorrectly, with hangups and other bad stuff. This means that all nodes except gateway must print nothing, which is done by setting **PRINT_DEBUG** to false.

### sprintf %u vs %lu
sprintf with incorrect formats can result in hard to understand bugs. Make sure all formats fit the types of their variables.
For example: if you sprintf “%u,%u” a (uint32, uint16) pair, the resulting print will be “uint32, 0”, because uint32 needs “%lu” format.

### Constant type
Make sure that the type of number constants matches your intention. By default, Arduino number constants are of int16 type, so if you make a constant without any suffixes that is greater than INT16_MAX=32768, the constant will overflow.  
`(1000 * 60 * 5)` < this will result in a bug  
`(1000ul * 60ul * 5ul)` < correct

### Millis() overflow safety
Millis() is uint32 so it’s maximum is 4bil ms which is ~50 days. Some code is overflow safe, other is not. Read this [thread](https://arduino.stackexchange.com/questions/12587/how-can-i-handle-the-millis-rollover) for more info or search online.

### RAM
Use free_ram() function to check for available RAM. Try to stay as far away as possible from running out. Also remember that various functions in the main code and libraries occupy extra RAM when their variables are on the stack.

### Debugging nodes
If a node stops working or appears to be down, the fastest way to check it's status is to "spy" with another node. For example, if you have a network like this `1->2->3` and node #2 appears to be down, you can make another node that pretends to be node #1 and sends packets to node #2. You can similarly spy by making a node listen to another node.
