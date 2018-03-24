## Unicode Characters and Strings
To represent the wide range of characters computers must handle we represent characters with more than one byte
* UTF-16 -- Fixed length - Two bytes
* UTF-32 -- Fixed length - Four bytes
* UTF-8  -- 1-4 bytes (recommended practice for encoding data to be exchanged between systems). Upwards compatible with ASCII and automatic detection between ASCII and UTF-8

**ord()** function tells us the numeric value of a simple ASCII character
> `print (ord('e'))`
> `101`

### Python Strings to Bytes
* When we talk to an external resource like a network socket we send bytes, so we need to **encode Python3 strings into a given character encoding**
* When we read data from an external resource, we must **decode it based on the character set so it is properly represented in Python 3 as a string.**
For more go [here](https://github.com/PragathiNS/online-courses/blob/master/Python/sockets.py)

### Using **`urllib`** library
This library does all the socket work for us and makes web pages look like a file. [urllib code](https://github.com/PragathiNS/online-courses/blob/master/Python/urllib_socket.py)

### Web Scraping
When a program pretends to be a browser and retrieves web pages, looks at those web pages, extracts information and then looks at more web pages.
**BeautifulSoup** [code](https://github.com/PragathiNS/online-courses/blob/master/Python/urllinks.py)
