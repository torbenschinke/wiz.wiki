Basically wiz is an object store, which represent all available wiz primitives to store it's things. Objects should be kept so small, that the executing environment can process objects data in memory entirely (take also compression into account, aka zip bombs), however it is up to the writer to decide which is best.

# Object
An object has at least a 3 byte overhead (type, compression when payload is up to 127 byte of data) which increases dynamically as the payload size increases. Overhead also depends on the used compression algorithm.
```
      0: uint8                |   1 byte: the type identifier of the object
      1: uint8                |   1 byte: compression algorithm of the object
      2: uvarint              |   1-10 byte: amount of bytes to follow (should not exceed 16.777.216 bytes)
      2+size(uvarint): []byte |   n bytes: payload bytes, as defined above
```

# Container Header
Marks a container and must be always the first node of a file and should not occur once again.
```
     type identifier:       00 = the container marker
     compression algorithm: 00 = no compression, this object is not allowed to be compressed, so that magic detectors work properly
     length:                12 = fixed length, 12 bytes to follow (wizc + sub format + version)
```

## Payload format
```
      0: 77 69 7a 63 |   4 byte: the ascii letters wizc
      0: 77 69 7a 61 |   4 byte: the custom sub format identifier of a specific application, e.g. "wiza". Therefore a wiz container file is identified as [00 00 03 77 69 7a 63].
      4: 00 00 00 03 |   4 byte: the version flag* of the wiz repository. This indicates which objects and how they are defined. Objects may be changed in future revisions but should be extended in a backwards compatible manner. If such a thing is not possible (e.g. by adding new kinds of objects) the number increases.
```
