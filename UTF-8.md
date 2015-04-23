[font](http://en.wikipedia.org/wiki/UTF-8)

The original specification covered numbers up to 31 bits.


Bits of code point | First code point | Last code point | Bytes in sequence | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6
-------------------| -----------------|---------------|-----------------|------|------|-----|-------|------|------
7|U+0000|U+007F|1|0xxxxxxx
11|U+0080|U+07FF|2|110xxxxx|10xxxxxx
16|U+0800|U+FFFF|3|1110xxxx|10xxxxxx|10xxxxxx
21|U+10000|U+1FFFFF|4|11110xxx|10xxxxxx|10xxxxxx|10xxxxxx
26|U+200000|U+3FFFFFF|5|111110xx|10xxxxxx|10xxxxxx|10xxxxxx|10xxxxxx|
31|U+4000000|U+7FFFFFFF|6|1111110x|10xxxxxx|10xxxxxx|10xxxxxx|10xxxxxx|10xxxxxx

Basically the first bit tells you how many bytes has the character. if is 0 there is not more bytes (same as ASCII). If starts with 11 it means there are 2 bytes (and the second one has to start with 1 as well), And so on. Max 6 bytes.

*Examples*

Character  | Binary code point       | Binary UTF-8                        | Hexadecimal UTF-8
-----------|-------------------------|-------------------------------------|-----------------
$ U+0024   | 0100100 | 00100100 | 24
¢ U+00A2   | 000 10100010 | 11000010 10100010 | C2 A2
€ U+20AC   | 00100000 10101100 | 11100010 10000010 10101100 | E2 82 AC
𐍈 U+10348 | 00001 00000011 01001000 | 11110000 10010000 10001101 10001000 | F0 90 8D 88

> An hexadecimal has 16 combinations = 2^4, so each 4 bits, 1 byte is represented as 0xABCD