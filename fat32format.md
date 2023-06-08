**Formatting an SD card**

1. Use [fat32format](https://github.com/anzz1/DotUI-X/files/11605079/fat32format.zip)
2. Set options
    - Drive  
        *The drive letter of your SD card*
    - Allocation unit size 
        | Card capacity | Allocation unit size |
        |---|---|
        | <= 128GB | 512 |
        | 256 GB - 1TB | 4096 |
        |  1.5TB - 2TB | 8192 |
        |  2.5TB - 4TB | 16384 |
        |  4.5TB - 8TB | 32768 |
        |  8.5TB - 16TB | 65536 |
    - Volume label  
        `MMP`
    - Quick Format:  
        :heavy_check_mark: *Yes* 
3. Press Start and wait for the process to finish.  
It can take a couple of minutes depending on the size and speed of the card.
