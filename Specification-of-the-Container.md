The wiz container format starts with some magic bytes followed by a version flag, followed by some custom magic bytes. One of the main intentions of the wiz format is to provide a common storage format for applications which wants to save their data similar to a zip file (e.g. like powerpoint using the zip format) but using the more advanced features of wiz. The sub format identifier helps to distinguish wiz containers of different applications easily, without any expensive parsing.

# Format

```
      0: 77 69 7a 63 |   4 byte: the ascii letters wizc (this must mark the first stripe in a container)
      4: 00 00 00 03 |   4 byte: the version flag*
      8: 77 69 7a 61 |   4 byte: the custom sub format identifier of a specific application, e.g. "wiza"
     12: ...         | ~128 KiB: reserved and unused bytes
131.072: ...         |  subsequent stripes (128 KiB each)
```

_*Some notes to the version flag: Actually this is the third generation of the wiz format. The first only existed on paper, the second was implemented largely based on the paper based specification but is proprietary. So this is the first which is open source._

# Known sub format identifiers
This is the list of all known publicly available sub format identifiers. 
```
wiza : the standard archive format of the command line tool
wizb : the format of the backup tool
```