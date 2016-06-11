## The win32-file-stat gem

The win32-file-stat gem redefines several core File::Stat methods so that they work (or work properly) on MS Windows.

### File::Stat#blksize

This method is unimplemented in core Ruby and returns nil. Using the win32-file-stat gem it returns the actual block size value. Normally this is 4k.

    # MRI
    File::Stat.new("C:\\").blkize # => nil

    # win32-file-stat
    File::Stat.new("C:\\").blksize # => 4096