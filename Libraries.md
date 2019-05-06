This project requires a number of libraries.

RadioHead: [https://github.com/PaulStoffregen/RadioHead](https://github.com/PaulStoffregen/RadioHead)  
Adafruit_SleepyDog: [https://github.com/adafruit/Adafruit_SleepyDog](https://github.com/adafruit/Adafruit_SleepyDog)  
OneWire: [https://github.com/PaulStoffregen/OneWire](https://github.com/PaulStoffregen/OneWire)  
DallasTemperature: [https://github.com/milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library)  

This project uses uses a modified version of Radiohead library. You need to download the latest version and then modify it. The modified file is available [here](https://github.com/Kvel2D/ecs193-wireless-sensor-network/blob/master/Radiohead%20mod/RHReliableDatagram.cpp). You can replace original file with the modified file. If that fails because of version incompatibility you can also directly apply the modification. This involves deleting these lines in function "sendtoWait":

```
#if (RH_PLATFORM == RH_PLATFORM_RASPI) // use standard library random(), bugs in random(min, max)
    uint16_t timeout = _timeout + (_timeout * (random() & 0xFF) / 256);
#else
    uint16_t timeout = _timeout + (_timeout * random(0, 256) / 256);
#endif
```

and inserting this line instead:

```
uint16_t timeout = _timeout;
```