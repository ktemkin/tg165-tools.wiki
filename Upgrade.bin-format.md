# Upgrade.bin format

The FLIR ```Upgrade.bin``` format is almost a plain binary format: is just has periodic checksums inserted every kilobyte. Its general format is:

```
[ 2 bytes    ] CRC-16 checksum (xmodem spec; so IV of 0x0000 and polynomial of 0x1021) of the following data section
[ 2 bytes    ] zeroes
[ 1024 bytes ] The data segment protected by the CRC.
```

The last segment (and only the last segment) can be shorter than 1024 bytes, in which case the CRC guards the shorter section. So, if the last section had 324 bytes of data, it'd look like:

```
[ 2 bytes    ] CRC-16 checksum (xmodem spec; so IV of 0x0000 and polynomial of 0x1021) of the following data section
[ 2 bytes    ] zeroes
[ 324 bytes  ] The data segment protected by the CRC.
```

(This is a bit of an odd format, as it can't detect truncations that occur on kilobyte boundaries. While those would be uncommon, one would think that the fact that the file is being passed along through a bunch of things that tend to have binary-sized buffers makes this marginally more likely.)