#Address Resolution Protocol

Allows you to giving one IP get the MAC address. Usually it will send a broad package to the network asking who has this ip, and some machine will answer.

Real example:
```ARP, Request who-has 192.168.1.42 tell 192.168.1.239, length 28```
```ARP, Reply 192.168.1.42 is-at b8:27:eb:17:xx:xx, length 46```

##ARP table
The computer cache this information int he ARP table, so everytime we need to look up for a IP we don't need to ask. If we want to see the table in our computer we can type
 ```arp -a```
this will give us the ARP table:
```
$ arp -a
my.router (192.168.1.1) at 30:85:a9:89:56:a4 on en0 ifscope [ethernet]
? (192.168.1.42) at b8:27:eb:17:xx:xx on en0 ifscope [ethernet] 
? (192.168.1.255) at ff:ff:ff:ff:ff:ff on en0 ifscope [ethernet]
? (192.168.59.3) at a:0:27:0:0:0 on vboxnet0 ifscope permanent [ethernet]
? (192.168.59.255) at ff:ff:ff:ff:ff:ff on vboxnet0 ifscope [ethernet]
? (192.168.99.1) at a:0:27:0:0:1 on vboxnet1 ifscope permanent [ethernet]
? (192.168.99.255) at ff:ff:ff:ff:ff:ff on vboxnet1 ifscope [ethernet]
```
In this case the ```192.168.1.42``` correspond with the raspberry

Delete one element: ```arp -d 192.168.1.1```

Delete all elements ```arp -d -a```

Add elements: ```arp -s 192.168.1.1 [MAC ADDR]```

##ARP traffic

If we want to check all the ARP traffic a machine send/receives we can with:
```tcpdump -lni any arp```

###Gratuitous arp

If you change the IP of one mac, you can notify the machine with a gratuitous arp, this will send an ARP reply to all the machines:
```ARP, Reply 192.168.1.42 is-at b8:27:eb:17:xx:xx, length 46```

~~We can do that executing:
```arping -A -I eth0 172.16.42.161```~~ doesn't work in OSX/Raspbian



Good [link](http://www.tummy.com/articles/networking-basics-how-arp-works/)
