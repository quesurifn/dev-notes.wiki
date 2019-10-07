# File Commands

- Finding files over 10M in Bash `sudo find / -type f -size +10M -exec ls -lh {} \;`
- Untar Tar GZ `tar xvzf file.tar.gz`



# Maintenance Commands
- Free Memory `sync; echo 3 > /proc/sys/vm/drop_caches`
- Remove old linux headers AND kernels `echo $(dpkg --list | grep linux-image | awk '{ print $2 }' | sort -V | sed -n '/'`uname -r`'/q;p') $(dpkg --list | grep linux-headers | awk '{ print $2 }' | sort -V | sed -n '/'"$(uname -r | sed "s/\([0-9.-]*\)-\([^0-9]\+\)/\1/")"'/q;p') | xargs sudo apt-get -y purge`