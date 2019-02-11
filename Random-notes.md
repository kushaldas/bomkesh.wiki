## Configuration + vars of algo + blocklist

https://github.com/trailofbits/algo/blob/master/config.cfg

Remember to check `adblock_lists:` in the above file. That is what being used to create the block list.

`/etc/systemd/system/dnsmasq.service.d/100-CustomLimitations.conf` this file contains the system resource limit of
`dnsmasq` service. We will have to increase that too.

https://download.dnscrypt.info/blacklists/domains/mybase.txt also contains a lot of hostnames which can be blocked.


## Need good ways to find out which domain belongs to which company?

????

## Need good ways to find out which IP belongs to which company?

Maybe we can query using IP, but, first we should do a reverse DNS lookup.

### Ransomware block list

https://ransomwaretracker.abuse.ch/blocklist/
