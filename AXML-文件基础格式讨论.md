# AXML 文件基础格式讨论

+ [参考链接 AXMLEdit](https://github.com/duangsuse/AXMLEdit)
+ [Gist](https://gist.github.com/duangsuse/3ae94e339eb188fa4ec8a87b6e105331)

首先：AXMLParser 它怎么看 AXML 文件格式：


```c
Axml -> little-endian
  int 0x00080003 （其实这种定义是不足够健壮的，它利用了 Top Chunk 的性质，硬编码了 Chunk Type 和 Chunk Header Length） 
  int chunkSize

  StringBlock strb

StringBlock -> little-endian
  skipCheckChunkTypeInt(CHUNK_STRINGPOOL_TYPE, CHUNK_NULL_TYPE)
  int chunkSize
  
  int stringCount
  int styleCount
  int flags
  int stringsOffset
  int stylesOffset
  prop isUTF8 = flags & 0x00000100

  int[stringCount] stringOffsets
  prop stringOwns = [stringCount; -1]

  if styleCount != 0 then int[styleCount] styleOffsets
  
  prop size = if styleCount != 0 then stylesOffset else chunkSize end - stringsOffset
  byte[size] strings
  strings = readFully

  if stylesOffset != 0 then
    prop size = (chunkSize - stylesOffset)
    styles = int[size / 4]
    prop remaining = size % 4
    if remaining >= 1 then while remaining-- >0 do skipByte
```