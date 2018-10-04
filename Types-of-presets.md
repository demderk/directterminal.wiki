# Types of presets

## Default preset

### About

Main preset. Сan be only one. If additional presets disabled or not exists, then starts at once.

### How to create

Create file config.xml in program directory.

### Settings

* [DisableUserPresets](https://github.com/demderk/directterminal/wiki/Types-of-settings#disableuserpreset)
* [COMPort](https://github.com/demderk/directterminal/wiki/Types-of-settings#comport)
* [BaudRate](https://github.com/demderk/directterminal/wiki/Types-of-settings#baudrate)
* [Parity](https://github.com/demderk/directterminal/wiki/Types-of-settings#parity)
* [DataBits](https://github.com/demderk/directterminal/wiki/Types-of-settings#databits)
* [StopBits](https://github.com/demderk/directterminal/wiki/Types-of-settings#stopbits)
* [LineEnding](https://github.com/demderk/directterminal/wiki/Types-of-settings#lineending)

### Example

```xml
<?xml version="1.0" encoding="utf-8"?>  
<config>  
<DisableUserPreset>false</DisableUserPreset>
<COMPort>COM5</COMPort>  
<BaudRate>9600</BaudRate>  
<Parity>None</Parity>   
<DataBits>8</DataBits>  
<StopBits>One</StopBits>  
<LineEnding>NL</LineEnding>  
</config>
```

## Additional presets

### About

Additional presets, сan be used both in addition to the main and separately.

### How to create

Create file by mask "config_*.xml" in program directory.
Words before "config_" is used as name of config.

###  Settings

* [COMPort](https://github.com/demderk/directterminal/wiki/Types-of-settings#comport)
* [BaudRate](https://github.com/demderk/directterminal/wiki/Types-of-settings#baudrate)
* [Parity](https://github.com/demderk/directterminal/wiki/Types-of-settings#parity)
* [DataBits](https://github.com/demderk/directterminal/wiki/Types-of-settings#databits)
* [StopBits](https://github.com/demderk/directterminal/wiki/Types-of-settings#stopbits)
* [LineEnding](https://github.com/demderk/directterminal/wiki/Types-of-settings#lineending)

### Example

```xml
<?xml version="1.0" encoding="utf-8"?>  
<config>  
<COMPort>COM5</COMPort>  
<BaudRate>9600</BaudRate>  
<Parity>None</Parity>   
<DataBits>8</DataBits>  
<StopBits>One</StopBits>  
<LineEnding>NL</LineEnding>  
</config>
```