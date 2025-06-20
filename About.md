# MonoTool

**MonoTool** is a Python-based utility designed to compress your PNG and TXT files.  
*More file types will be supported in the future!*

Additionally, you have the option to encrypt your compressed files.  
*Note: Encryption may result in a file size larger than the original.*  
To encrypt your file, simply respond to the prompt by entering a password, and you're all set!

---

## MonoTool's Compression Details

MonoTool employs efficient compression techniques to reduce file sizes without sacrificing quality:

**For TXT Files:**
- Converts text files to binary format
- Utilizes the zlib compression library for effective size reduction
- Maintains the integrity of the original content, ensuring no data loss

**For PNG Files:**
- Applies a series of filters to optimize the image data (not applicable to color images)
- Converts the filtered image data to binary format
- Uses zlib for compression, achieving significant size reductions while preserving visual quality
- Maintains perfect fidelity, ensuring that the decompressed image is identical to the original

*All compression is completely reversible - you'll get back bit-for-bit identical files when decompressed!*

---

## MonoTool's Capabilities

After some initial testing, MonoTool has demonstrated efficiency in the following areas:

1. **Compression Efficiency**: 
   - Generally reduces file size slightly; however, for TXT files, this can lead to significant size reductions, especially when patterns are present.
   
2. **Size Increase**: 
   - Occasionally, the compression may not reduce the file size and could even increase it (this is primarily observed with PNG files). The reasons for this are not entirely clear, but it may relate to color channels and other technical factors.  
   *However, this occurrence is rare!*