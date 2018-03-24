## Unicode Characters and Strings
To represent the wide range of characters computers must handle we represent characters with more than one byte
* UTF-16 -- Fixed length - Two bytes
* UTF-32 -- Fixed length - Four bytes
* UTF-8  -- 1-4 bytes (recommended practice for encoding data to be exchanged between systems). Upwards compatible with ASCII and automatic detection between ASCII and UTF-8

**ord()** function tells us the numeric value of a simple ASCII character
> `print (ord('e'))`
> `101`

