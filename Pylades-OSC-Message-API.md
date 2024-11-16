This page describes the Open Sound Control message - based API, used between the Pylades VCVRack module and the Pylades TouchOSC preset.

**Version: 2.0.0**

## From Pylades VCVRack to OSC Controller

### /fader

Sends mapped parameter control value as a 14-bit integer range 0..16535

| Name          | Type      | Value         | Notes                                          |
| ------------- |:---------:|:-------------:|------------------------------------------------|
| Id            | Integer   | `1`           | Id of mapped OSC controller                    |
| Value         | Integer   | `'5461'`      | Value of controlled parameter as 14bit integer |

```
ADDRESS(/fader) INT32(0) INT32(5461
```

### /fader/info

Sends extended parameter information for display on the OSC Controller.

| Name          | Type      | Value         | Notes                                     |
| ------------- |:---------:|:-------------:|-------------------------------------------|
| Id            | Integer   | `1`           | Id of mapped OSC controller               |
| DisplayValue  | String    | `'4.6225'`    | Display value of controlled parameter     |
| ParameterName | String    | `'-01-: pan'` | Parameter name.                           |

```
ADDRESS(/fader/info) INT32(2) STRING(0 ) STRING(Pulse width)
```

### /pylades/version

Reports the RSBATechModules VCVRack plugin version

| Name          | Type      | Value         | Notes                                     |
| ------------- |:---------:|:-------------:|-------------------------------------------|
| Version       | String    | `'2.1.0'`     | RSBATechModules plugin version            |

```
ADDRESS(/pylades/version) STRING(2.1.0)
```

## To Pylades VCVRack from OSC Controller

### /pylades/resend

Requests that the connected Pylades module sends the current mapped parameter list (sent By Pylades as individual ```/fader``` and ```/fader/info``` messages).

```
ADDRESS(/pylades/resend)
```

### /pylades/version

Requests the RSBATechModules plugin version from the connected Pylades VCVRack module

```
ADDRESS(/pylades/version)
```

## Acknowledgments

This API was adapted and modified from the excellent [OSC'elot VCVRack plugin](https://library.vcvrack.com/OSCelot/OSCelot) by [TheModularMind](https://github.com/The-Modular-Mind). 