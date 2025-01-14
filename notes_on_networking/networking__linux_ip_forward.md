[Home](./Home) / [Notes on Networking](notes_on_networking) /

----------

# Linux ip_forward

If the option is enabled, then the packages, coming to one
interface addressed to the subnet of another interface will
be forwarded to that interface.

I guess (TODO: check it), that if there are multiple interfaces,
then the packages will be forwarded onlyl to the interface with
matching subnet.

Question (TODO: test it): If no matching subnet is found, then
I guees the packages will not be forwarded, right? (and if the
gateway is not configured... and not routing is configured).

If my understanding is correct, additionally one of the
interfaces may be marked as a gateway. Then all the traffic,
which does not match the subnets of all theinterfaces will go
there.

I guess with routing tables it should also be possible to explicitly
specify which subnets should be forwarded to which interface, but
I don't know for sure...


proc interfaces:

* IPv4: /proc/sys/net/ipv4/ip_forward
* IPv6: /proc/sys/net/ipv6/conf/all/forwarding

Using them (to disable echo 0):
```
$ echo 1 > /proc/sys/net/ipv4/ip_forward
$ echo 1 > /proc/sys/net/ipv6/conf/all/forwarding
```

Same result with `systl` command:
```
$ sysctl net.ipv4.ip_forward=1
net.ipv4.ip_forward = 1
$ sysctl net.ipv6.conf.all.forwarding=1
net.ipv6.conf.all.forwarding = 1
```

Permanent change in config `/etc/sysctl.conf`
```
$ cat /etc/sysctl.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

Reload config:
```
$ sysctl --load /etc/sysctl.conf
```


## References

* [Kernel IP Forwarding, Baeldung.com](https://www.baeldung.com/linux/kernel-ip-forwarding)

----------

[Home](./Home) / [Notes on Networking](notes_on_networking) /
