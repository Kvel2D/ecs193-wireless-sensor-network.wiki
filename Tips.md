### Serial
Print to Serial without anything reading the Serial is bad, causes Arduino to work incorrectly, with hangups and other bad stuff. This means that all nodes except gateway must print nothing, which is done by setting **PRINT_DEBUG** to false.

### sprintf %u vs %lu
If you sprintf “%u,%u” for (uint32, uint16), then you get “uint32, 0”, because uint32 needs “%lu” format

### Constant type
Make sure that the type of number constants matches your intention. By default, Arduino number constants are of int16 type, so this constant will result in a bug: (1000 * 60 * 5). The max int value is 65536 and you’ll get an overflow. (1000ul * 60ul * 5ul) works correctly.

### Millis() overflow safety
Millis() is uint32 so it’s maximum is 4bil ms which is ~50 days. Some code is overflow safe, other is not. Read this [thread](https://arduino.stackexchange.com/questions/12587/how-can-i-handle-the-millis-rollover) for more info or search online.

### RAM
Use free_ram() function to check for available RAM. Try to stay as far away as possible from running out. Also remember that various functions in the main code and libraries occupy extra RAM when their variables are on the stack.
