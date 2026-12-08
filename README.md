# [Steffen Wendzel](https://www.wendzel.de)'s Network Covert Channel Tools

This repository contains some of my covert channel projects and also refers to some other repositories where I host my additional covert channel projects.

If you need an introduction, check out **[my free open online class on network covert channels](https://github.com/cdpxe/Network-Covert-Channels-A-University-level-Course/)**.

## In this repository:

- [Unified description of hiding methods](https://github.com/cdpxe/NetworkCovertChannels/tree/master/describing_stego_methods) for covert channels/steganography, 2025 (published: ARES Workshops 2025/CUING workshop 2025)
- [pcaw](https://github.com/cdpxe/NetworkCovertChannels/tree/master/pcaw), 2012 (published: ICIMP 2012): *Protocol Channel-aware Active Warden* (`pcaw`) is a countermeasure to reduce the error-free transmission performance of so-caled *protocol switching covert channels* (see below). I wrote this tool in 2012 while working on my PhD thesis. [Documentation (PDF)](https://doi.org/10.5281/zenodo.24985869)
- [pct](https://github.com/cdpxe/NetworkCovertChannels/tree/master/pct), 2008: *Protocol Channel Tool*: `pct` is a PoC implementation to show that so-called protocol channels/protocol switching covert channels are feasible. [Documentation (PDF)](https://doi.org/10.5281/zenodo.24985869)
- [phcct](https://github.com/cdpxe/NetworkCovertChannels/tree/master/phcct), 2007: *Protocol Hopping Covert Channel Tool*: `phcct` was the first (2007) implementation of a protocol hopping covert channel. [Documentation (PDF)](https://doi.org/10.5281/zenodo.24985869)
- [vstt](https://github.com/cdpxe/NetworkCovertChannels/tree/master/vstt), 2006: *Very Strange Tunneling Tool*: This was my first network covert channel tool. I wrote `vstt` as a second semester undergraduate student. It can tunnel through ICMP, TCP, ...

## My other covert channel projects on GitHub

- [AMPhitryon](https://github.com/cdpxe/AMPhitryon), 2026 (published: IFIP SEC 2026), even short packets leave traces, so we should consider makeing them even shorter: a compression algorithm for censorship circumvention/covert channels.
- [AdullamoT](https://github.com/cdpxe/AdullamoT/), 2026 (published: IH&MMSec 2026), using IoT devices as relays for time-decoupled covert data exchange.
- [NELphase](https://github.com/cdpxe/NELphase), 2012+2017: *Network Environment Learning Phase* (a tool that implements a covert channel capable of performing an network environment learning (NEL) phase and that can be used to test active and passive wardens).
- [CCEAP](https://github.com/cdpxe/CCEAP), 2016 (published: ACM CCS'16): *Covert Channel Educational Analysis Protocol* (a tool for teaching network covert channel patterns).

## Tools published together with my (PhD) students

The following tools were implemented by my students.

- [LSH-based DNS Tunneling Detection](https://github.com/bobo-le/lsh-dns-tunnel-detection), 2026 (a successor to the the Domainator work (see below) using LSH-based detection). Code author: P. Ruffing.
- [Silent History Protocol](https://github.com/gXeeXqBHuHDFTaEnff3Z/SHP), 2026 (published: Journal of Information Security and Applications, 2026): This is a implementation of *covert channel amplification* using network flows instead of single packets (that are used in the case of *DYST*). Code author: C. Weissenborn.
- [Network StegAnalysis Warden](https://github.com/Stego-Punk-Lab/steganalysis-warden), 2026 (published: CUING 2026): An active warden to analyze and counter stegomalware in research laboratories. Code author: F. Gross.
- [Domainator DNS Tunneling Detection](https://github.com/dreamingdust/domainator-dataset), 2025 (published: ARES 2025): This tool and dataset enable the detection of *real-world* DNS tunneling malware. Previous works focused (almost entirely) on open source tunneling software instead of real-world malware. Also, Domainator is capable of identifying the *type* of malware and it can also infer a malware's *behavior*, not just it's presence. Code author: D. Petrov.
- [DYST](https://github.com/NIoSaT/DYST), 2022-2025 (published: IEEE TDSC, 2025): This is an implementation of a so-called history covert channel that allows *covert channel amplification*. Code authors: S. Zillien and T. Schmidbauer.
- [OPPRESSION](https://github.com/Stego-Punk-Lab/OPPRESSION), 2024 (published: ACM AsiaCCS 2024): An implementation of a history covert channel that is based on online text repositories. Code authors: S. Zillien and T. Schmidbauer.
- [WiFi Reconnection-based Covert Channel](https://github.com/NIoSaT/WiFi_Reconnection_CovertChannel), 2021 (published: IFIP SEC 2021). This PoC code demonstrates a WiFi reconnection-based covert channel that exploits pattern [PT15 (Artificial Reconnections)](https://patterns.omi.uni-ulm.de/NIHPattern/) by forcing WiFi clients to reconnect. The channel can provide anonymity for covert sender and covert receiver. Code author: S. Zillien.
- [CoAP Reset-/Reconnection-based Covert Channels](https://github.com/NIoSaT/CoAP-Covert-Channels), 2021 (published: EICC 2021): Realizes reset/reconnection-based covert channels through CoAP. Code authors: S. Zillien and L. Hartmann.

## Other Stego Tools

- Luca's list of stego tools on Github: [https://github.com/lucacav/steg-tools](https://github.com/lucacav/steg-tools)
