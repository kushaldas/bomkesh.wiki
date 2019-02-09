- [algo](https://github.com/trailofbits/algo)
- Wireshark
- dumpcap (read the man page)
- tshark (read the man page)
- iptables (we will block/unblock using this).
- dnsmasq (algo already enables blocking using this) 

## Server default OS

`Ubuntu 18.10`



## Basic architecture

algo setup a [wireguard](https://www.wireguard.com/) based VPN box in the cloud. For the experiment, I am using DigitalOcean. By default, it uses the cheapest droplet, means 1GB RAM and 1 VCPU (keep that in mind).

In this setup, we get `wg0` interface for all the traffic from the VPN. We will be dumping all packets from this interface using `dumpcap`. Maybe we will dump in every 5 seconds and process the file using some sort of queue.

### How to convert pcap(ng) files to our usable Python data?

I am using `tshark` to convert the data into `JSON` file first, then add them into a database using `sqlalchemy`. [SQLite](https://sqlite.org/index.html) should be good enough to start working on. I have added a lot of extra indexes of the tables, though that increases the size of the database file, the queries are amazingly fast.


# Random notes below

## Configuration + vars of algo

https://github.com/trailofbits/algo/blob/master/config.cfg

Remember to check `adblock_lists:` in the above file. That is what being used to create the block list.

`/etc/systemd/system/dnsmasq.service.d/100-CustomLimitations.conf` this file contains the system resource limit of
`dnsmasq` service. We will have to increase that too.

https://download.dnscrypt.info/blacklists/domains/mybase.txt also contains a lot of hostnames which can be blocked.