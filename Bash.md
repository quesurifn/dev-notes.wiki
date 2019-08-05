# File Commands

- Finding files over 10M in Bash `sudo find / -type f -size +10M -exec ls -lh {} \;`
- Untar Tar GZ `tar xvzf file.tar.gz`



# Maintenance Commands
- Free Memory `sync; echo 3 > /proc/sys/vm/drop_caches`