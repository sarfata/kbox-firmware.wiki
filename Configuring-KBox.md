KBox looks for a file named `kbox-config.json` on the SDCard when it starts.

## Configuration options

This is what a KBox configuration file looks like. You can find [more examples in `extras/config`](https://github.com/sarfata/kbox-firmware/tree/master/extras/config)


```
{
  "imu": {
    "enabled": true,
    "frequency": 5
  },
  "wifi": {
    "enabled": true
  },
  "serial1": {
    "inputMode": "nmea",
    "outputMode": "nmea",
    "baudRate": 38400
  },
  "serial2": {
    "inputMode": "nmea",
    "outputMode": "nmea",
    "baudRate": 4800,
    "nmeaConverter": {
      "xdrPressure": false,
      "xdrAttitude": false,
      "xdrBattery": false
    }
  },
  "nmea2000": {
    "txEnabled": true,
    "rxEnabled": true
  }
}
```
