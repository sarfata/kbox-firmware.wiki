KBox looks for a file named `kbox-config.json` on the SDCard when it starts.

## Configuration options

This is what a KBox configuration file looks like. You can find [more examples in `extras/config`](https://github.com/sarfata/kbox-firmware/tree/master/extras/config)


```
{
  "imu": {
    "enabled": true,
    "frequency": 20,
    "enableHdg": true,
    "enableHeelPitch": true,
    "mounting": "verticalPortHull"
  },
  "barometer": {
    "enabled": true,
    "frequency": 1
  },
  "wifi": {
    "enabled": true,
    "nmeaConverter": {
      "xdrPressure": true,
      "xdrAttitude": true,
      "xdrBattery": true,
      "hdm": true,
      "mwv": true,
      "rsa": true
    },
    "accessPoint": {
      "enabled": true,
      "ssid": "KBox"
    },
    "client": {
      "enabled": false,
      "ssid": "your-boat-network",
      "password": "super-secret"
    }
  },
  "serial1": {
    "inputMode": "nmea",
    "outputMode": "nmea",
    "baudRate": 38400,
    "nmeaConverter": {
      "xdrPressure": true,
      "xdrAttitude": true,
      "xdrBattery": true,
      "hdm": true,
      "mwv": true,
      "rsa": true
    }
  },
  "serial2": {
    "inputMode": "nmea",
    "outputMode": "nmea",
    "baudRate": 4800,
    "nmeaConverter": {
      "xdrPressure": false,
      "xdrAttitude": false,
      "xdrBattery": false,
      "hdm": true,
      "mwv": true,
      "rsa": true
    }
  },
  "nmea2000": {
    "txEnabled": true,
    "rxEnabled": true
  }
}
```
