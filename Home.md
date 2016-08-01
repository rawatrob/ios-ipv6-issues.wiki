IPV6 Issue has resolved,

There is no issues with our code but the issue with IP( Internet Protocol )address As all you know that what is IPV4  and IPV6. A little bit brief here

IPV4:- IPv4 stands for Internet Protocol version 4. IPv4 uses 32 bits for its Internet addresses. That means it can support 2^32 IP addresses in total — around 4.29 billion. That may seem like a lot, but all 4.29 billion IP addresses have now been assigned to various institutions, leading to the crisis we face today.



IPv6:- it is the sixth revision to the Internet Protocol and the successor to IPv4. As previously stated, IPv6 utilizes 128-bit Internet addresses. Therefore, it can support 2^128 Internet addresses — 340,282,366,920,938,000,000,000,000,000,000,000,000 of them to be exact. That's a lot of addresses, so many that it requires a hexadecimal system to display the addresses. In other words, there are more than enough IPv6 addresses to keep the Internet operational for a very, very long time

Now come to the point

I have an .pls file which is run on ipv4 but not with  ipv6.URL is given below

eg: http://173.193.205.96:8218/listen.pls

173.193.205.96- It has 32 bit means, IPV4  Group ip address.

So how it can be run with IPV6 ?

Solution:

Nowadays many server use double ip (ipv4 and ipv6) or using the converter tool, which can be convert ipv4 to ipv6

If we run the above url with ipv6 then it will not work, but if we get the host name of the IP address then it can be run with ipv6

For testing I use the below url which can provide a  host name

http://www.hcidata.info/host2ip.cgi

Now  the host name of 173.193.205.96  is sc8.streamingpulse.info


http://173.193.205.96:8457/listen.pls  ----- Not working with ipv6 as you know

http://sc8.streamingpulse.info:8457/listen.pls -  It can run with ipv6

So I think Now you can get the point..
