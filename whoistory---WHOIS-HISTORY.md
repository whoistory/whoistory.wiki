# Introduction
This repository contains some scripts that can be used as 'Maltego Local Transforms' for RIPE Historical WHOIS records.
It aims to visualise relations between historical WHOIS objects and its attributes; it's just one more tool for security researchers and incident responder in their quest for attribution.

# Prerequisites
This code was tested with:
* Python (version 2.7.10 on Mac OS X 10.13.6)
* Maltego Classic (version 4.1.12.11480, and Java 1.8.0_131)

But it should also work with other versions.

# Limitations

* This code will only work with WHOIS objects registered the RIPE Database for now.
* It's about Internet Number Resources (IP addresses, AS numbers), not domains
* PoC code might not work properly for all use cases.

# Road map

* Clean up, improve current code
* Add code to query APNIC and AFRINIC historical WHOIS records

# Disclaimer

I'm not a coder, so the code might need some improvements. 
This code is part of an MSc project; it's not production grade, and there is currently no official support.
However, let me know if you've found bugs, have feature requests, or want to participate in this small project.

# Installation & Configuration
_Assumption: you have installed a recent version of Python and Maltego Classic._

## 1. Create four **new entities** in Maltego Classic:
**Historical WHOIS record**: representing a specific version of a historical WHOIS record. It must have the following format: `<object>,<version>`
* The object itself has two different formats:
* `<internet resource number>`
* **Examples**: `198.0.0.2` , `34.9.8.0/24` , `as1234` , `2a02:a211:8880:2200:478:9f15:a81b:37d3` , 
* or, for **Organisation** or **Maintainer** objects:
* `<type:object-key>`
* **Examples**: `organisation:ORG-RIEN1-RIPE`, `mntner: MYCOMPANY-MNT`
* **Name**: `ripe.HistoricalWhoisRecord`
* “Historical WHOIS record” format examples: `193.0.0.0,3` , `organisation:ORG-RIEN1-RIPE,2`

**Timestamp**: a free-form text field (string), representing the creation date/time of a historical WHOIS record for a specific object.
* **Name**: `RIPENCC.Timestamp`
* “Timestamp” format example: `2014-11-07T14:14:55`

**WHOIS Maintainer**: a free-form text field (string), representing the unique ID of the maintainer of a specific WHOIS object.
* **Name**: `RIPENCC.WHOISMaintainer`
* “WHOIS Maintainer” format example: `MYCOMPANY-MNT`

**WHOIS Handle**: a free-form text field (string), representing the unique ID of certain object attributes (admin-c, tech-c, abuse-c, notify) of a specific WHOIS object. These attributes are also referred to (in some cases) as: NIC handle.
* **Name**: `RIPENCC.WHOISHandle`
* “WHOIS Handle” format example: `MYTECH-C`

