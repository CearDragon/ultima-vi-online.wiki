

## Type 0: Unknown
_Not yet seen._

## Type 1: World Update Message

The payload structure is as follows:

### Message Structure

| # of Bytes | Field | Description |
|------------|-------|-------------|
| 4          | Time  | 4-byte float indicating hours since some arbitrary day's midnight. |
| 2          | Map X Coordinate to Show | Coordinate of the top-left corner of the screen. |
| 2          | Map Y Coordinate to Show | Coordinate of the top-left corner of the screen. Since the screen is 24 tiles high, do not go over 1000, or the client will crash. |
| x          | Mask  | The bytes here indicate which parts of the map are 'visible' or 'masked off'. There is no length indication; it just reads 'enough' bytes to build the mask for the 32x24 tiles, starting at the top-left and scanning line by line. Each byte's 7 LSBs count the number of tiles affected, with the MSB indicating 'masked' (0) or 'unmasked' (1). |
| x          | Unknown | Part of it consists of a 16-bit count, followed by a sequence of `skip-tiles, obj-nr, frame` entries. Near the end, there are 4 bytes that come back in Type 9 and 10 messages, possibly representing a 32-bit character ID. |

## Type 2: Special Effects Message

The payload structure is as follows:

### Message Structure

| # of Bytes | Field | Description |
|------------|-------|-------------|
|2|count|Number of effect structs to follow |
|x|payload|Effect Structs being transmitted|

### Effect Payload Structure

| # of Bytes | Field | Description |
|------------|-------|-------------|
|2|Effect Type|see table below for list of types|
|2|X1|type specific meaning|
|2|Y1|type specific meaning|
|2|X2|type specific meaning|
|2|Y2|type specific meaning|
|2|MORE|type specific meaning|
|4|WAIT|(a float), indicates time to wait?<br>float is probably (MSB 1 bit of sign, 8 bits exponenent and 23 bits of mantissa LSB); beware of endianness.|
|x|text|if this was a text effect (effect type 3), you'll find X2 bytes of actual text here, otherwise x=0|

### Effect Types

| # of Bytes | Field | Description |
|------------|-------|-------------|
|0|Unknown|?|
|1|Hit|x1,y1 indicate where to draw the hit (coordinates define a tile on the map, not a pixel on the screen!)<br>X2 indicates the damage number to draw. (0 means no number is drawn)<br>Y2 is 124, but this has no discernable meaning.<br>More is 1 |
|2|Unknown|?|
|3|Text-Event|X1,Y1 indicate where the text is shown on the screen<br>X2 length of text (byte count) following this event struct.<br>Y2 Unknown (maybe higher bits of length, but that's a very long message)<br>MORE portrait to show.(187 is the empty portrait)<br>X1,Y1 = 2047, 1023 indicates global text.|
|4|Sound-Effect|example:<br>2 effect<br>1/0/ 1 effect to follow<br>4/0/235/1/111/0/249/1/146/0/5/0/0/0/128/63|
|16|Miss|x1,y1 indicate where to draw the miss (coordinate on the map, not on the screen!), X2 is 0. Y2 is ?. More ? Wait ? |