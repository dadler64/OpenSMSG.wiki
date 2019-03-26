# top10.sve

This is a special type of [[SVE File Format]] which contains the game's record of the top 10 players. This file should be 1560 bytes long which is comprised of 10 "chunks" that are 156 byte in size. Each chunk contains on of the records in order from 1 to 10. Below is a table which represents the contents of one of these chunks.

| Offset | Content |
|--------------|---------|
| 0x0    | **Name of pro golfer** used in save game (16 bytes based off max name size in [[PRO File format]]) |
| 0x40   | **Name of Golf Course** in save game (32 bytes estimated size) |
| 0x80   | **Course Fun Rating** (16 bit signed integer) |
| 0x84   | 
| 0x88   |
| 0x98   | **Unknown** 4 byte segment containing `ff ff ff ff` |