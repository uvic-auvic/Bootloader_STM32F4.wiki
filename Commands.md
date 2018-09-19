### From computer to device ### 
|Command|Argument|Done?|Full Name|Function|Example|Device Returns|
|---|---|---|---|---|---|---|
|RID|N/A| No| Return ID | Returns the system's ID identifying what it is |RID\n|String with Device ID|
|START|N/A| No| Start Bootloader| If sent within 2 seconds of device startup, device enters Bootloader| START\n| DEVICE_ID: device specific ID\r\n MAX_PACKET_SIZE: packet size configured in device\r\n| 

### From device to computer ###
|Command|Argument|Done?|Full Name|Function|Example|Computer Returns|
|---|---|---|---|---|---|---|
|NEXT|N/A| No| Send next packet | Device is requesting the next packet |NEXT\n|Next packet from computer|

*All bytes are LSB*