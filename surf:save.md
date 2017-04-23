## surf:save([file, format])
- **file** (string)  
File path  
- **format** (string)  
Image format (see below)  
  
Saves the surface into the image format and returns the image data (string).  
If a file path is not supplied, it doesn't save to a file.  
Supported formats:  
- "nft"  ([npaintpro](http://www.computercraft.info/forums2/index.php?/topic/5029-145-npaintpro/) and [sketch](http://www.computercraft.info/forums2/index.php?/topic/17587-sketch-photoshop-inspired-image-editor-for-computercraft/))
- "nfp" (default)([ComputerCraft paint](http://computercraft.info/wiki/Paint))  
- "rif" ([Riko4 image format](https://gist.github.com/incinirate/a73bffb10eae31a6763d1658ec9eb3b9))  
- "bmp" (24-bit non-bitmasked only)
 