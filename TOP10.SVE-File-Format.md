This is a special type of [[SVE File Format]] which contains the game's record of the top 10 players. This file should be 1560 bytes long which is comprised of 10 "chunks" that are 156 bytes in size. Each chunk contains a record for a top 10 course in order from 1 to 10. Below is a table which represents the contents of one of these chunks.

## File Structure
| Offset |   Size   |     Content     | About |
|------- | -------- | --------------- | ----- |
| 0x0    | 16 bytes | **Player Name** | Name of the Pro Golfer of the course that the player controls. The size is based off the max name size found in [[PRO File format]] (15 characters with `0x00` at the end) |
| 0x40   | 32 bytes | **Course Name** | This is being estimated as a 32 bit string (31 chars with `0x00` at the end). The course name only appears on the top course in the Top 10 Screen |
| 0x80   | 2 bytes | **Fun Rating**   | A simple 16 bit signed integer. Unknown if `0xffff is the limit` | 
| 0x84   | 2 bytes | **Skill Rating** | A simple 16 bit signed integer which need to be divided down by 10^x where x gets the rating down to a decimal that has 2 places and is less than 10. There doesn't seem to be any rounding going on for the decimals. Unknown if `0xffff is the limit` |
| 0x88   | 2 bytes | **Balance**      | A simple 16 bit signed integer. Unknown if `0xffff is the limit` |
| 0x98   | 4 bytes | **Unknown**      | A constant 4 byte (32 bit) segment containing `ff ff ff ff` found in the last 4 bytes of each chunk. Could be a possible checksum or way for the game to know it is the end of a chunk? |

## Course Total Score
You might have noticed that the total score data is missing above. The course score for any of those 10 courses doesn't seem to be stored in this file. My best guess is that the overall score is calculated using a formula in the game and the three represented ratings in the file. This page will be updated as more research into this is done.

It should be noted that next to the total score is a multiplier from `(x1)` up to `(x4)`. It is unknown if this is part of the suspected formula mentioned above.