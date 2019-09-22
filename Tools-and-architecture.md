- [algo](https://github.com/trailofbits/algo)
- Our golang tools for packet capture
- redis as the queue
- Flask web app from this repo for frontend

## Server default OS

- `Ubuntu 18.04`
- `Ubuntu 19.10`



## Basic architecture

algo setup a [wireguard](https://www.wireguard.com/) based VPN box in the cloud. For the experiment, I am using DigitalOcean. By default, it uses the cheapest droplet, means 1GB RAM and 1 VCPU (keep that in mind).

In this setup, we get `wg0` interface for all the traffic from the VPN. We will be dumping all packets from this interface using [bomcapture](https://github.com/kushaldas/bomcapure) tool. It will put the data in the different queues in redis.


## Different Data queues

### dnsqueue

This stores the DNS queries from the system.

### dnsanswers

This stores all the DNS query answers we receive.

### packets

This will store all the other types of data packet details.

```
                                                      +-------------------------------------------------------------------------------------------+
                                                      |                                                                                           |                   +----------------------------+
                                                      |                                     Redis                                                 |                   |                            |
                                                      |                                                                                           |                   |         ajit               |
                                                      +-----------------+----------------+----------------+----------------+----------------------+                   |                            |
                                                      |                 |                |                |                |                      |                   |  This will monitor queues  |
                                                      |                 |                |                |                |                      |                   |  and save them to the db.  |
                                                      |                 |                |                |                |                      |                   |  It will also requeue for  |
                                                      |                 |                |                |                |                      |                   |  the web application.      |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
+----------------------+                              |                 |                |                |                |                      |                   |                            |
|                      |                              |                 |                |                |                |                      |                   |                            |
|    bomcapture        |                              |    dnsqueue     | dnsanswer      |   packets      |     iptables   |                      |                   |                            |
|                      |                              |                 |                |                |                |                      |                   |                            |
|    Capturing from    |                              |                 |                |                |                |                      |                   |                            |
|    wg0               +----------------------------->+                 |                |                |                |                      |                   |                            |
|                      |                              |                 |                |                |                |                      |                   |                            |
|                      |                              |                 |                |                |                |                      |                   |                            |
|                      |                              |                 |                |                |                |                      |                   |                            |
+----------------------+                              |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      |                 |                |                |                |                      |                   |                            |
                                                      +-----------------+----------------+---------------------------------+----------------------+                   +----------------------------+
                                                                                                          ++












                                            +------------------------------------------------------------------------------------------------------------------------+
                                            |                                                                                                                        |
                                            |                                                                                                                        |
                                            |                                                                                                                        |
                                            |                                                                                                                        |
                                            |          Bomkesh, the web app in flask. It will execute iptables commands and write back to iptables queue             |
                                            |          and for everything else will read from redis and database as required.                                        |
                                            |                                                                                                                        |
                                            |                                                                                                                        |
                                            +------------------------------------------------------------------------------------------------------------------------+

```


## FAQ

### Why can't bomcapure process the data and also save in the db?

Because there will be a lot of packets coming in, and it has to process them fast. That is why we are pushing the data
into **redis** for further processing.