# aerismodsdk python package FAQs

## I want to check if my module is registered in network

Command to run

~~~
$ poetry run aeriscli modem
~~~

## I want to check if I am able to access internet from my device.

Command to run

~~~
$ poetry run aeriscli packet ping 8.8.8.8
~~~

## I want to resolve DNS

Command to run

~~~
$ poetry run aeriscli packet lookup google.com
~~~


## Q & A

### Configuring modem
~~~
$ poetry run aeriscli config
>> ATE0
<< OK
Modem mfg (ublox, quectel, telit) [quectel]: quectel
COM port (USB0, USB1, USB2, USB3, USB4) [USB2]: USB2
~~~

### Enabling edrx
~~~
$ poetry run aeriscli edrx enable
>> ATE0
<< OK
edrx is now enabled for LTE-M
~~~

### Entering AT commands
~~~
$ poetry run aeriscli interactive
>> ATE0
<< ATE0
OK
>> ATE0
<< OK
Enter AT command or type exit
>> AT
>> AT
<< OK
>>
~~~

### GET request on 8.8.8.8
~~~
$ poetry run aeriscli packet get 8.8.8.8
~~~

### DNS lookup request on google.com
~~~
$ poetry run aeriscli packet lookup google.com
~~~

### Ping request on 8.8.8.8
~~~
$ poetry run aeriscli packet ping 8.8.8.8
~~~

### Sending UDP packets to 8.8.8.8
~~~
$ poetry run aeriscli packet udp 8.8.8.8
~~~

### Enabling PSM mode
~~~
$ poetry run aeriscli psm enable
>> ATE0
<< ATE0
OK
TAU: 60 s
TAU config: 01111110
Active time: 30
Active time config: 00001111
>> ATE0
<< OK
>> AT+CPSMS=1,,,"01111110","00001111"
<< OK
>> AT+QCFG="psm/urc",1
<< OK
~~~