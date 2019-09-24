- [algo](https://github.com/trailofbits/algo)
- Our golang tools for packet capture & processing
- redis as the queue
- Flask web app from this repo for frontend

## Server default OS

- `Ubuntu 18.04`
- `Ubuntu 19.10`



## Basic architecture

![General diagram](https://kushaldas.in/images/general-bomkesh.png)

algo setup a [wireguard](https://www.wireguard.com/) based VPN box in the cloud. For the experiment, I am using DigitalOcean. By default, it uses the cheapest droplet, means 1GB RAM and 1 VCPU (keep that in mind).

In this setup, we get `wg0` interface for all the traffic from the VPN. We will be dumping all packets from this interface using [bomcapture](https://github.com/kushaldas/bomcapure) tool. It will put the data in the different queues in redis.

For normal packets, we will only capture outgoing packets now.

![Current architecture](https://kushaldas.in/images/current_bomkesh_20190924.png)

^^ right click and view the image in full size.

## Different Data queues on redis

### dnsqueue

This stores the DNS queries from the system.

### packets

This will store all the other types of data packet details.

### rawpackets

This queue will be filled up *bomcapture** tool, and the **ajit** will parse the information, save to db, and
requeue to the other queues for the web application.


## Applications running

- **bomcapture**: this captures the raw packets from `wg0` and pushes to `rawqueue` queue
- **ajit**: processes the packets, and pass them to right queue to be consumed by the web app, also will save to db.
- **bomkesh**: the actual web app with which the users can interact on their phone.

## Security Implications

- We have to be very sure on sanitizing the user input for the blocking/unblocking ip/hostnames

## Open Questions

- How to block any host/company efficiently?
- What all ways should we allow to block?
- Which database to use? For small vms, a sqlite db is better. Problem: only one can write to it at a time.



## FAQ

### Why can't bomcapure process the data and also save in the db?

Because there will be a lot of packets coming in, and it has to process them fast. That is why we are pushing the data
into **redis** for further processing.