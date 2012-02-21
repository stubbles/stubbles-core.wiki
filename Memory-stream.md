# Memory streams

Sometimes it is helpful if one can read or write data into memory. For such purposes the `net\stubbles\streams\memory\MemoryInputStream` and `net\stubbles\streams\memory\MemoryOutputStream` exist. While the memory input stream class expects the content to be read from as string parameter for its constructor, the memory output stream does not expect a value on construction, but offers an additional method `getBuffer()` which returns all data written to this stream so far.

The memory input stream is a seekable stream.
