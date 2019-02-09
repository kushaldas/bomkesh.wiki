## Configuration + vars of algo + blocklist

https://github.com/trailofbits/algo/blob/master/config.cfg

Remember to check `adblock_lists:` in the above file. That is what being used to create the block list.

`/etc/systemd/system/dnsmasq.service.d/100-CustomLimitations.conf` this file contains the system resource limit of
`dnsmasq` service. We will have to increase that too.

https://download.dnscrypt.info/blacklists/domains/mybase.txt also contains a lot of hostnames which can be blocked.