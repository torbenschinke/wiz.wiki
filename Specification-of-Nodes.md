Basically wiz is just a specification of different nodes. In general a node should be kept so small, that the executing environment can process nodes in memory entirely (take also compression into account, especially after decompression), however it is up to the writer to decide which is best in the intended use case.

# Nodes in general
A node always starts with a byte identifier and is usually followed by a varuint so that it has usually a 2 byte overhead (the type and the length referring to 0-127 byte payload) which increases dynamically as the payload size increases. Overhead also depends on the used compression algorithm, if a node supports that at all. The payload of a node should not exceed something reasonable, e.g. ZFS uses 128KiB but you may even go into the range of MiB to increase efficiency.


# Header node
Marks a container and must be always the first node of a file and should not occur once again. If it does (e.g. for recovery purposes), it is not allowed to be contradictory. Wiz containers can simply be identified using the magic bytes [0x00 0x77 0x69 0x7a 0x63].
```
       name                value        length         type
---------------------|---------------|-----------|----------------
     node type             0x00         1 byte      byte  
     magic             [77 69 7a 63]    4 byte      [4]byte
     sub format magic    [* * * *]      4 byte      [4]byte
     version               0x03         4 byte      uint32

```
The version indicates which nodes and how they are defined. A node format may be changed in future revisions but should be extended in a backwards compatible manner. If such a thing is not possible (e.g. by adding new kinds of nodes) the number increases.

_Some notes to the version flag: Actually this is the third generation of the wiz format. The first only existed on paper, the second was implemented largely based on the paper based specification but is proprietary. So this is the first which is open source. First thoughts have been done a decade ago._

The known sub format identifiers of all known publicly available sub format identifiers. 
```
wiza : the standard archive format of the command line tool
wizb : the format of the backup tool
```

# Configuration node
The wiz repository (as defined by the file) may include different properties. These properties are important to open the repository properly, e.g. picking the correct hash algorithm. This node must always be the second after the header.

```
       name                value        length         type
---------------------|---------------|-----------|----------------
     node type             0x01         1 byte      byte  
     config version        0x00         4 byte      uint32
     hash algorithm        0x*          1 byte      byte

```

The hash algorithms are used for merkle trees or similar structures and are defined as follows:
```
SHA256 : 0x00
```


# Boundary node
The writer is allowed to insert boundary nodes at will. Readers can use this to find back a synchronization point to recover nodes from damaged files. Nodes are not necessarily aligned to physical sectors. For example, if the length of a node has been deflected, all following nodes cannot be found trivially anymore. Using the boundary node allows a search algorithm to discard arbitrary bytes until it finds the next boundary. It is a tradeoff between wasting bytes for the boundary and setting the window for recovery which impacts loosing undamaged objects, because nodes cannot be read backwards (see also the Reverse node).

```
       name                value        length         type
---------------------|---------------|-----------|----------------
     node type             0x02         1 byte      byte  
     hash algorithm     the boundary    1 byte      [31]byte

```

The boundary is defined as follows and is not intended to be changed. A scanner must be robust enough to detect random or attacking fake boundaries:
```
--wizBoundary7MA4YWxkTrZu0gW0gW = 
[2d 2d 77 69 7a 42 6f 75 6e 64 61 72 79 37 4d 41 34 59 57 78 6b 54 72 5a 75 30 67 57 30 67 57]
```

# Free node
Marks a free area. This may have been inserted after a delete operation or for padding purposes.

```
       name                value        length         type
---------------------|---------------|-----------|----------------
     node type             0x03         1 byte      byte  
 free bytes following       *          1-10 byte    varuint

```


# Reverse node
Nodes cannot be read backwards, because their header comes before data which is unspecified. Reading backwards is mostly not required at all, however due to the append only approach, the last written nodes are usually very interesting as an entry point.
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