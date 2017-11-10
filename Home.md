## What is this?
[`Packetz`](https://github.com/picatz/packetz) is a simple [network capturing](https://en.wikipedia.org/wiki/Network_packethttps://en.wikipedia.org/wiki/Network_packet) capturing library for [Crystal](https://crystal-lang.org/) that is built with [`LibPcap`](https://github.com/the-tcpdump-group/libpcap).

## Why LibPcap?
`LibPcap` is used by industry-standard tools like [`Wireshark`](https://www.wireshark.org/), [`tcpdump`](https://github.com/the-tcpdump-group/tcpdump), and _plenty_ more. So, interfacing with this library felt natural.

However, `packetz` attempts to abstract away some of the not-so-nice features of `LibPcap`; things like depreciated functions and non-thread-safe function calls aren't used under the hood. But, you can still call them if you'd like. You also won't need to remember any of `LibPcap`'s more confusing naming conventions either!

## Use Cases
Right now, `packetz` is best suited to be used as a packet capturing tool. You can setup captures in monitor mode, get the default network interface name to listen on and even list out all the available network interfaces available to capture on.

This allows you to build simple packet capturing and network interface tooling to fit your needs.






