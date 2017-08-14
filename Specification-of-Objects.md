Basically wiz is an object store, which represent all available wiz primitives to store it's things. Objects should be kept so small, that the executing environment can process objects data in memory entirely (take also compression into account, aka zip bombs), however it is up to the writer to decide which is best.

# Object
An object has at least a 3 byte overhead (type, compression with 0 byte payload) which increases dynamically as the payload size increases. Overhead also depends on the used compression algorithm.
```
      0: uint8                |   1 byte: the type identifier of the object
      1: uint8                |   1 byte: compression algorithm of the object
      2: uvarint              |   1-10 byte: amount of bytes to follow (should not exceed 16.777.216 bytes)
      2+size(uvarint): []byte |   n bytes: payload bytes, as defined above
```

# 0x00 - Header
Marks a container and must be always the first node of a file and should not occur once again. If it does, it is not allowed to be contradictory.
```
     type identifier:       00 = the header marker
     compression algorithm: 00 = no compression, this object is not allowed to be compressed, so that magic detectors work properly
     length:                12 = fixed length, 12 bytes to follow (wizc + sub format + version)
```

## Payload format
```
      0: 77 69 7a 63 |   4 byte: the ascii letters wizc. Therefore a wiz container file is identified as [00 00 12 77 69 7a 63].
      0: 77 69 7a 61 |   4 byte: the custom sub format identifier of a specific application, e.g. "wiza"
      4: 00 00 00 03 |   4 byte: the version flag* of the wiz repository. This indicates which objects and how they are defined. Objects may be changed in future revisions but should be extended in a backwards compatible manner. If such a thing is not possible (e.g. by adding new kinds of objects) the number increases.
```
_*Some notes to the version flag: Actually this is the third generation of the wiz format. The first only existed on paper, the second was implemented largely based on the paper based specification but is proprietary. So this is the first which is open source._

## Known sub format identifiers
This is the list of all known publicly available sub format identifiers. 
```
wiza : the standard archive format of the command line tool
wizb : the format of the backup tool
```

# 0x01 - Configuration
The wiz repository (as defined by the file) may include different properties. These properties are important to open the repository properly, e.g. picking the correct hash algorithm. This object must always be the second after the header.

```
     type identifier:       01 = the configuration marker
```

## Payload format
```
      0: uint8 |   1 byte: the version of the configuration, current as specified by this document is 00
      1: uint8 |   1 byte: used hash algorithm for merkle trees or similar structures (00 = SHA256)
```

# 0x02 - Boundary
The writer is allowed to insert boundary objects at will. Readers can use this to find back a synchronization point to recover objects from damaged files. Objects are not necessarily aligned to physical sectors. For example, if the length of an object has been deflected, all following objects cannot be found trivially anymore. Using the boundary object allows a search algorithm to discard arbitrary bytes until it finds the next boundary. It is a tradeoff between wasting bytes for the boundary and setting the window for recovery which impacts loosing undamaged objects, because objects cannot be read backwards.

```
     type identifier:       02 = the boundary marker
     compression algorithm: 00 = no compression, this object is not allowed to be compressed, so that detectors work properly
     length:                28 = fixed length
     payload:               [2d 2d 77 69 7a 42 6f 75 6e 64 61 72 79 37 4d 41 34 59 57 78 6b 54 72 5a 75 30 67 57] (--wizBoundary7MA4YWxkTrZu0gW)
```

# 0x03 - Free
Marks a free area. This may have been inserted after a delete operation or for padding purposes.
```
     type identifier:       03 = the free marker
     compression algorithm: 00 = no compression, this object is not allowed to be compressed, as it does not make sense.
```

# 0x04 - Reverse
Objects cannot be read backwards, because their header comes before data which is unspecified. Reading backwards is mostly not required at all, however due to the append only approach, the last written nodes are usually very interesting as an entry point.
```
     type identifier:       04 = the reverse marker
     compression algorithm: 00 = no compression, this object is not allowed to be compressed, which would be inefficient.
     length:                4 = fixed length
```

## Payload format
```
      0: uint32 |   4 byte: the length of the preceding node, including overhead.
```
To read backwards, you have to read the last 3+4 bytes first. It must be of the form [04 00 04 * * * *]. Then seek back length + 7 bytes to read previous node as always.

# 0x05 - Blob
A blob node just contains payload bytes and has not a specific structure.
```
     type identifier:       05 = the blob marker
```

# 0x06 - Stream
A stream node defines a list of 64 bit node pointers referring to either other stream nodes or blob nodes. Evaluation needs to be recursive on stream nodes to grab all blob nodes in the required order. This allows the writer to create trees of blobs so that small changes within a large file and reusing large parts of the unchanged file becomes possible. The original wiz defined this as an entire merkle tree, which is unneeded at all, because integrity was ensured only at the commit and tree level anyway. The only downside is that a blob node cannot be verified from it's own definition, which is not a bad thing because we can hold this information in the hash tree lookup once and avoid the additional redundancy.

```
     type identifier:       06 = the stream marker
```

## Payload format
```
      0: uint32   |   2 byte: the amount of 64bit node pointers
      8: []uint64 |   amount * 8 byte node pointers
```

# TBD

Index node: z.b. am dateianfang um remote nicht alles laden zu müssen z.b. für Backup Tool. Kann aber auch als Footer benutzt werden 
Tree, H-Tree, B-Tree, Merkle-Tree, AES-Key

# Design questions
Do we really need the type AND compression byte? Most nodes/objects never needs a compression. We could simply enumerate data nodes with each compression type (e.g. x = data + none, y = data + gzip, z = data + lzma ...

Is it a node or an object?  

64 bit Pointer structure? signed bit is set => a pointer referring to a different file => 4 byte addressing a file + 4 byte addressing the offset => enough files but offset limited to max 4GiB. Sounds feasible. Have everything in a single file allows 63bit offsets and addresses up to 8 PiB. Using the extra files addressing 16 EiB would be possible. Does not look like we need 128bit pointers in the next few years.