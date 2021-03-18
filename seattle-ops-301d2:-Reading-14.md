   Here's what I picked up on about port scanning.

* There are three responses.
* Open, which means it's listening. Depending on the type on scan you do it could be say so or not say anything.
* Closed, not listening. This could also come back as RST.
* Filtered, dropped or block. The computer doesn't even bother to respond.

There are also different types of port scans.

* Ping scan. Looks for ICMP replies.
* TCP Half Open which sends a SYN packet waiting for a SYN, ACK packet.
* TCP connect that completes the TCP handshake.
* UDP which specify targets a port.
* Stealth scan which uses a variety of different flags and protocol. Usually FIN   