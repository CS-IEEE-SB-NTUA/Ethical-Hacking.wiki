
# pwntools
Pwntools is a "CTF framework and exploit development library". Really just a really really useful module for pwn(duh) challs and scripting remote connections(necessary for many crypto and misc challenges)

##### Opening a connection
To create a "connection" object simply use the `remote()` function like so:
`conn = remote(<host>, <port>, <other options(if any)>)`.
This object supports many methods to "talk" to remote servers, or even local processes.
There're many `<other options>` you can use when creating the object such as specifying protocol(UDP instead of TCP) but they're not often used. The most important option is probably adding `level= "debug"` which will print to standard output ALL information exchanged between your machine and the remote host.

e.g.
```python
from pwn import *
conn = remote("127.0.0.1", 12345, level= "debug") 
```
##### Interacting
There are many ways you can use pwntools to interact with a server. You can do so manually by doing `conn.interactive()` which will print to standard output whatever you receive and from standard input you can send data through the connection. Alternatively, you can script everything by using methods like `conn.recvline()` and `conn.sendline()` to receive and send ONE line of data(VERY useful since it automatically detects newlines)

Data going back and forth through the connection will be in bytes so decoding and encoding it appropriately is necessary.
e.g.
```python
from pwn import *

conn = remote("127.0.0.1", 12345)
some_data = conn.recvline() # will just receive a line of data, and save it in the variable "some_data"

# process the data however you like
# e.g. if the data is a number and we want to add 5 to it and send it back we would do:
some_data = int(some_data.decode()) # decode bytes and then convert to integer
some_data += 5 
some_data = str(some_data).encode() # convert processed integer to string and encode to bytes

conn.sendline(some_data) # send the data back
conn.interactive() # switch to interactive, server might potentially send more data and we can send back the responses manually

```
Pwntool supports many other advanced functionalities such as `conn.recvuntil(b'some_string')` which will receive data until `b'some_string'` is received. Or even `conn.sendlineafter(b'when_to_stop', b'what_to_send')` which will receive data until `b'when_to_stop'` has been received and then immediatelly send `b'what_to_send'` back through the connection. 

#### Cheatsheet
A short cheatsheet with basic pwntools utilities as well as ways you can parse data
|Commands/Functions         |Description          |
|:------------- |:-------------|
| `remote(<host>, <ip>, <other_options>)`&nbsp;&nbsp;&nbsp;| create a "connection" object |
| `conn.recvline()`      | receive one line of data from a "connection" object named `conn`      |
| `conn.sendline(<mydata>)` | send `mydata` through the `conn` connection as well as a newline   |
|`conn.interactive()`|switches the connection to interactive mode where all received data is printed, and sending data is manual|
|`conn.recvuntil(<stophere>)`|receives from `conn` until `stophere` is received|
|`conn.sendlineafter(<stophere>, <sendthis>)`|combines `recvuntil(<stophere>)` and `sendline(<sendthis>)`|
|`mystr.encode()`|encodes `mystr` as bytes|
|`mybytes.decode()`|decodes the bytes stored in `mybytes` as a string|
|`int()`, `str()`|cast data from string to integer and from integer to string(also do other  more general/useful stuff)|
|`conn.recvline().decode().split()`|an example of how to receive a line, decode it and split it to a list(look up what `split()` does), useful for parsing specific parts of the received data|
