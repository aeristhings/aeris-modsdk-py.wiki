# aerismodsdk python package wiki

This package is intended to provide both an SDK and CLI for common radio modules.

This is not production code. There is no formal support provided by Aeris for this SDK.

## Installation

OS environments tested so far: 
* Raspberry pi

Python environments tested so far:
* Python 3.7.5 / pip 19.3.1

Installation / upgrade:

A step by step series of examples that tell you how to get a development env running

Step 1: Clone the source to your local machine
~~~
$ git clone https://github.com/aeristhings/aeris-modsdk-py.git
~~~
Step 2: Install dependencies
~~~
$ cd aeris-modsdk-py
$ poetry install
~~~
Step 3: Verify development environment working
~~~
$ poetry run aeriscli
~~~


## Usage information
The --help option can be used at any level to get more information about usage

~~~
$ poetry run aeriscli --help

Usage: aeriscli [OPTIONS] COMMAND [ARGS]...

Options:
  -v, --verbose             Verbose output
  -cfg, --config-file TEXT  Path to config file.
  --help                    Show this message and exit.

Commands:
  config       Set up the configuration for using this tool
  edrx         eDRX commands
  fw           firmware commands
  http         HTTP commands
  info         Module information
  interactive  Interactive mode
  modem        Modem information
  network      Network commands
  packet       Packet commands
  pi           pi commands
  psm          PSM commands
  reset        Reset module
  udp          UDP commands

~~~

## Configuration command
For nearly all commands, you will need to configure the sdk with information about your modems.

You must configure the tool for other sdk commands to work properly
~~~
$ poetry run aeriscli config --help

Usage: aeriscli config [OPTIONS]

  Set up the configuration for using this tool

Options:
  --modemmfg [ublox|quectel|telit]
                                  Modem manufacturer.
  --comport [ACM0|S0|S1|USB0|USB1|USB2|USB3|USB4]
                                  Modem COM port.
  --apn TEXT                      APN to use
  --help                          Show this message and exit.
~~~

## eDRX command
Used to interact with the configured modem's Extended Discontinuous Receive feature

~~~
$ poetry run aeriscli edrx --help

Usage: aeriscli edrx [OPTIONS] COMMAND [ARGS]...

  eDRX commands

Options:
  --help  Show this message and exit.

Commands:
  disable  Disable eDRX
  enable   Enable eDRX
  info     Get current eDRX settings
~~~

## Interactive command
Used to open up interactive AT command shell with the configured modem 

~~~
$  poetry run aeriscli interactive

Enter AT command or type exit
>>
~~~

## Modem command
Used to show information about the configured modem

~~~
$  poetry run aeriscli modem

['/dev/ttyS0', '/dev/ttyUSB3', '/dev/ttyUSB2', '/dev/ttyUSB1', '/dev/ttyUSB0']
COM port found: /dev/ttyUSB2
>> ATI
<< Quectel
BG96
Revision: BG96MAR04A01M1G

OK
>> AT+CREG?
<< +CREG: 1,0

OK
>> AT+COPS?
<< +COPS: 0,0,"Sprint Aeris",8

OK
>> AT+CSQ
<< +CSQ: 31,99

OK
~~~

## Packet command
Used to start a network operations

~~~
$  poetry run aeriscli packet --help

Usage: aeriscli packet [OPTIONS] COMMAND [ARGS]...

  Packet commands

Options:
  --help  Show this message and exit.

Commands:
  get
  lookup
  ping
  udp
~~~

### Packet get command

~~~
$  poetry run aeriscli packet get --help

Usage: aeriscli packet get [OPTIONS] HOST
~~~

### Packet lookup command

~~~
$  poetry run aeriscli packet lookup --help

Usage: aeriscli packet lookup [OPTIONS] HOST
~~~

### Packet ping command

~~~
$  poetry run aeriscli packet ping --help

Usage: aeriscli packet ping [OPTIONS] HOST
~~~

### Packet udp command

~~~
$  poetry run aeriscli packet udp --help

Usage: aeriscli packet udp [OPTIONS] HOST
~~~