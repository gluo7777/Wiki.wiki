# Base64
## Problem
Common protocols such as smtp (email) only allow non-binary (each character has a max length of 8-bits) data to be transferred. To send images, audio, software, binary files are converted to ascii using binary-to-text algorithms such as Base64.
## Background
Base64 has 6-bit characters for a total of 2^6 or 64 characters, hence the name.
## How it works
Break binary data into groups of 3 bytes (8 bits), then convert to bit stream.
> ¢é or 9BA2E9 in hex becomes 100110111010001011101001.

Break bit stream into 4 groups of 6 bits.
> 100110111010001011101001 becomes 100110 111010 001011 101001. 

Convert each 6-bit into a base-6 number (just normal binary to decimal conversion).
> 100110 111010 001011 101001 becomes 38 58 11 41.

Use Base64 encoding [table](https://en.wikipedia.org/wiki/Base64#Base64_table) to translate characters.
> 38 58 11 41 becomes m 6 L p.

In situations where 1 or 2 bytes are left over from first step, add bytes with a value of 0 (00000000) to form a group of 3 bytes. Zero 6-bits are converted to = instead of A.
> 9BA2 becomes 10011011 10100010 00000000

> 100110 111010 001000 000000

> 38 58 8 0

> m 6 I =