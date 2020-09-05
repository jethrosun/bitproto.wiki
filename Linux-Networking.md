
sysctl net.ipv4.icmp_echo_ignore_broadcasts = 0

To change it, add this line to /etc/sysctl.conf.
Then reload: sysctl -p /etc/sysctl.conf

## Reference:

https://www.debian.org/doc/manuals/securing-debian-manual/network-secure.en.html

https://ahelpme.com/tag/icmp_echo_ignore_broadcasts/

https://dok.readthedocs.io/en/latest/linux/multicast.html

https://sites.google.com/site/linuxunixoutsourcing/home/linux_support