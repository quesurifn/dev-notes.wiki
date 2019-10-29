# File Commands

- Finding files over 10M in Bash `sudo find / -type f -size +10M -exec ls -lh {} \;`
- Untar Tar GZ `tar xvzf file.tar.gz`



# Maintenance Commands
- Free Memory `sync; echo 3 > /proc/sys/vm/drop_caches`
- Remove old linux headers AND kernels `dpkg -l 'linux-*' | sed '/^ii/!d;/'"$(uname -r | sed "s/\(.*\)-\([^0-9]\+\)/\1/")"'/d;s/^[^ ]* [^ ]* \([^ ]*\).*/\1/;/[0-9]/!d'|grep -E "(image|headers|modules)" | grep -v hwe | xargs sudo apt-get purge`