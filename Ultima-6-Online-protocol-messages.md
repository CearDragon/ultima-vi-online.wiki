_Note:  This documentation was found in some files @CearDragun had found and forwarded along.  I've formatted them to markdown and cannot yet attest to their accuracy_

---

This lists my results (so far) of attempts to reverse engineer the u6o protocol messages. A pity they're liable to change. This information is useful in building a client (or server) for different platforms than just Windows. I've made my own skeleton client, proxy, and server to find most of these things out, although Galleon Dragon did provide the general message format and most of the type 2 message payload format.

With the July 13th version, new messages have been introduced, and it looks like older messages have been changed too (pathfind message seems to be changed). I'll try to keep things updated to the new situation.

_Last update: 2005-07-16_

## General message format

| # of bytes | Field    | Description |
|------------|---------|-------------|
| 4          | ID      | Currently this is 169/184/199/214 |
| 2          | Checksum | 16-bit little-endian, taken over length, type, and data fields, just add all the individual values |
| 2          | Length  | 16-bit little-endian, indicates how many more bytes are in the message |
| 1          | Type    | See list of types |
| x          | Data    | x is length-1 |

Multibyte data is sent little-end first.

## Message types

[Host Specific](https://github.com/CearDragon/ultima-vi-online/wiki/Ultima-6-Online-protocol-messages/_edit#host-message-types) 

[Client Specific](https://github.com/CearDragon/ultima-vi-online/wiki/Ultima-6-Online-protocol-messages/_edit#client-message-types)


### Full List 
| Type | Name | Sent By | Description |
|------|------|---------|-------------|
| 0    | unknown | ?       | never seen yet |
| 1    | world update | server | see below (only partially decoded so far) |
| 2    | special effect | server | most of the payload structure given by Galleon Dragon. See below. |
| 3    | character update | server | see below for payload description |
| 4    | cursor update | server | payload is a 16-bit object number to stick to cursor. Use `0xFFFF` to clear |
| 5    | key-event | client | see below |
| 6    | local talk request | client | payload has text to speak. Sender doesn't have to quote anymore but must strip nasty characters (at least `\` and `@`). `/me` at the start means 'don't quote the text' |
| 7    | talk to location | client | 2 times 2 bytes for x, y coordinates, then text to speak |
| 8    | status text | server | things like the who_list etc., payload is the text to display |
| 9    | request character name | client | see below |
| 10   | return character name | server | see below |
| 11   | next song to play | server | see also message 30. Payload is one byte:<br> - 0: U6-BOOT.MID<br> - 1: U6-BRIT.MID<br> - 2: U6-CREAT.MID<br> - 3: U6-DUNG.MID<br> - 4: U6-END.MID<br> - 5: U6-FORES.MID<br> - 6: U6-GARG.MID<br> - 7: U6-HORNP.MID<br> - 8: U6-INTRO.MID<br> - 9: U6-MELEE.MID<br> - 10: U6-STONE.MID<br> - 11: U6-THEME.MID |
| 12   | global talk request | client | payload has text to speak. 30-second wait enforced by both server and client to prevent spamming |
| 13   | set multiple object number | client | a 2-byte word as payload: value of the 'shift' number. If the number entered is bigger than `0xffff`, `0xffff` is sent anyway. |
| 14   | wind direction | server | payload is 1 byte, not sure if I understand how it works properly. Possible mapping:<br> - 0=SE<br> - 1=SC<br> - 2=SW<br> - 3=SC<br> - 4=CE<br> - 5=CC<br> - 6=CW<br> - 7=CC<br> - 8=NE<br> - 9=NC<br> - 10=NW<br> - 11=NC |
| 15   | Attack mode on | client | no payload, server to send numbers for monsters (next update will be with attack numbers) |
| 16   | Attack target | client | 1-byte payload: target to attack. `payload=0` if `1` is pressed, `1` if `2` was pressed, etc. |
| 17   | Attack mode cancelled | client | |
| 18   | unknown | client? | sending it to the client doesn't do anything noticeable |
| 19   | display 'typing' request | client | no payload |
| 20   | don't display 'typing' request | client | no payload |
| 21   | Pathfind request to location | client | since new version uses absolute coordinates |
| 22   | Start end-game sequence | server | plays endgame sequence. May need to `JUMP 908,841` first to see all the action. Works once per client run. |
| 23   | You're casting a staff spell, select target please | server | payload: 1 word, number of spell that will be cast |
| 24   | Start playing (keyboard displayed) | server | payload: 1 byte<br> - 0: Lute<br> - 1: Harpsichord<br> - 2: Harp<br> - 3: Panpipes<br> - 4: Xylophone |
| 25   | key down | client | payload: 1 byte per key pressed, key mapping not yet 100% understood |
| 26   | key up | client | payload: 1 byte per key released |
| 27   | play note | server | payload: 1 byte instrument and 1 byte per note number |
| 28   | end note | server | payload: 1 byte instrument and 1 byte per note number |
| 29   | end playing | server | no payload |
| 30   | play effect/song | server | payload: 3 bytes |
| 250  | piss-off message | server | payload: |
| 251  | keepalive request | client | no payload |
| 252  | Remove from party | server | 1 byte party member slot of character to remove/kill |
| 253  | Nice quit | server | no payload; like when going to sleep at the inn |
| 254  | Incorrect Version, please download new version | server | no payload. Client will quit |
| 255  | connection request | client | sent after choice is made from main menu, not immediately on connecting. See below for format |

### Host Message Types

| Type | Name | Sent By | Description |
|------|------|---------|-------------|
| 0    | unknown | ?       | never seen yet |
| 1    | world update | server | see below (only partially decoded so far) |
| 2    | special effect | server | most of the payload structure given by Galleon Dragon. See below. |
| 3    | character update | server | see below for payload description |
| 4    | cursor update | server | payload is a 16-bit object number to stick to cursor. Use `0xFFFF` to clear |
| 10   | return character name | server | see below |
| 11   | next song to play | server | see also message 30. Payload is one byte:<br> - 0: U6-BOOT.MID<br> - 1: U6-BRIT.MID<br> - 2: U6-CREAT.MID<br> - 3: U6-DUNG.MID<br> - 4: U6-END.MID<br> - 5: U6-FORES.MID<br> - 6: U6-GARG.MID<br> - 7: U6-HORNP.MID<br> - 8: U6-INTRO.MID<br> - 9: U6-MELEE.MID<br> - 10: U6-STONE.MID<br> - 11: U6-THEME.MID |
| 14   | wind direction | server | payload is 1 byte, not sure if I understand how it works properly. Possible mapping:<br> - 0=SE<br> - 1=SC<br> - 2=SW<br> - 3=SC<br> - 4=CE<br> - 5=CC<br> - 6=CW<br> - 7=CC<br> - 8=NE<br> - 9=NC<br> - 10=NW<br> - 11=NC |
| 22   | Start end-game sequence | server | plays endgame sequence. May need to `JUMP 908,841` first to see all the action. Works once per client run. |
| 23   | You're casting a staff spell, select target please | server | payload: 1 word, number of spell that will be cast |
| 24   | Start playing (keyboard displayed) | server | payload: 1 byte<br> - 0: Lute<br> - 1: Harpsichord<br> - 2: Harp<br> - 3: Panpipes<br> - 4: Xylophone |
| 27   | play note | server | payload: 1 byte instrument and 1 byte per note number |
| 28   | end note | server | payload: 1 byte instrument and 1 byte per note number |
| 29   | end playing | server | no payload |
| 30   | play effect/song | server | payload: 3 bytes |
| 250  | piss-off message | server | payload: |
| 253  | Nice quit | server | no payload; like when going to sleep at the inn |
| 254  | Incorrect Version, please download new version | server | no payload. Client will quit |


### Client Message Types
| Type | Name | Sent By | Description |
|------|------|---------|-------------|
| 0    | unknown | ?       | never seen yet |
| 5    | key-event | client | see below |
| 6    | local talk request | client | payload has text to speak. Sender doesn't have to quote anymore but must strip nasty characters (at least `\` and `@`). `/me` at the start means 'don't quote the text' |
| 7    | talk to location | client | 2 times 2 bytes for x, y coordinates, then text to speak |
| 9    | request character name | client | see below |
| 12   | global talk request | client | payload has text to speak. 30-second wait enforced by both server and client to prevent spamming |
| 13   | set multiple object number | client | a 2-byte word as payload: value of the 'shift' number. If the number entered is bigger than `0xffff`, `0xffff` is sent anyway. |
| 15   | Attack mode on | client | no payload, server to send numbers for monsters (next update will be with attack numbers) |
| 16   | Attack target | client | 1-byte payload: target to attack. `payload=0` if `1` is pressed, `1` if `2` was pressed, etc. |
| 17   | Attack mode cancelled | client | |
| 18   | unknown | client? | sending it to the client doesn't do anything noticeable |
| 19   | display 'typing' request | client | no payload |
| 20   | don't display 'typing' request | client | no payload |
| 21   | Pathfind request to location | client | since new version uses absolute coordinates |
| 25   | key down | client | payload: 1 byte per key pressed, key mapping not yet 100% understood |
| 26   | key up | client | payload: 1 byte per key released |
| 251  | keepalive request | client | no payload |
| 255  | connection request | client | sent after choice is made from main menu, not immediately on connecting. See below for format |

---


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