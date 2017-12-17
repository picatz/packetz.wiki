## What is this?
[`Packetz`](https://github.com/picatz/packetz) is a [network packet capturing](https://en.wikipedia.org/wiki/Network_packethttps://en.wikipedia.org/wiki/Network_packet) capturing library for [Crystal](https://crystal-lang.org/) built with the [`LibPcap`](https://github.com/the-tcpdump-group/libpcap) API under the hood.

## Why LibPcap?
`LibPcap` is used by industry-standard tools like [`Wireshark`](https://www.wireshark.org/), [`tcpdump`](https://github.com/the-tcpdump-group/tcpdump), and _plenty_ more. Interfacing with this library felt natural and was genuinely trivial with the power of the [Crystal](https://crystal-lang.org/) language.

## Improving the LibPcap API with Crystal
This project attempts to abstract away some of the _not-so-nice_ features of `LibPcap`. You can easil run into things like depreciated functions we don't use and we refuse to use non-thread-safe function calls wherever possible under the hood. 

You also won't need to remember any of `LibPcap`'s more confusing naming conventions either! Everything you need has been turned into a friendly Crystal method. 

## Use Cases
Right now, `packetz` is best suited to be used as a packet capturing tool. You can setup captures in monitor mode, get the default network interface name to listen on and even list out all the available network interfaces available to capture on -- and that's _just a few_ of the thing you can do out of the box.

This allows you to build simple packet capturing and network interface tooling to fit your needs.


