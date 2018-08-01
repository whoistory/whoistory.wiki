# WHOIS HISTORY

# Introduction
This `whoistory` repository contains some scripts that can be used as 'Maltego Local Transforms' for RIPE Historical WHOIS records.
It aims to visualise relations between historical WHOIS objects and its attributes; it's just one more tool for security researchers and incident responders in their quest for attribution.

# Prerequisites
* Some experience with Maltego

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

# Installation & Configuration
_Assumption: you have installed a recent version of Python and Maltego Classic._

## 1. Create four **new entities** in Maltego Classic:
The creation of Custom Entities is explained in the following section of the [Maltego User Guide](https://docs.paterva.com/en/user-guide/ribbon-menu/entities-tab/#creating-new-entities).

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
* **Name**: `ripe.Timestamp`
* “Timestamp” format example: `2014-11-07T14:14:55`

**WHOIS Maintainer**: a free-form text field (string), representing the unique ID of the maintainer of a specific WHOIS object.
* **Name**: `ripe.WHOISMaintainer`
* “WHOIS Maintainer” format example: `MYCOMPANY-MNT`

**WHOIS Handle**: a free-form text field (string), representing the unique ID of certain object attributes (admin-c, tech-c, abuse-c, notify) of a specific WHOIS object. These attributes are also referred to (in some cases) as: NIC handle.
* **Name**: `ripe.WHOISHandle`
* “WHOIS Handle” format example: `MYTECH-C`

_**NB**: you can choose your own unique names for these new entities. Additionally, you will have to find an icon for each of these for entities._

## 2. Get the scripts for the transforms

Download for the Basic Python Library for Local Transform offered by Paterva:
[https://docs.paterva.com/media/downloads/MaltegoTransform-Python.zip](https://docs.paterva.com/media/downloads/MaltegoTransform-Python.zip)

Extract: `MaltegoTransform.py`, _(not really needed, as it is also downloadable from the `whoistory` repository directly)_.

From this repository, you'll need:
* `MaltegoTransform.py`
* `GetHistoricalWHOISVersions.py`
* `HistoricalWHOISVersionsToObjectAttributes.py`

Put these scripts in a dedicated directory for all your Maltego Local Transforms.

**`GetHistoricalWHOISVersions.py`**: this script will get historical WHOIS records (only the version numbers) for the following RIPE Database objects:

* **INETNUM**:      (IPv4 address information)
* **INET6NUM**:     (IPv6 address information)
* **AUT-NUM**:      (Autonomous System Number information)
* **MNTNER**:       (Responsible maintainer of an object)
* **ORGANISATION**: (Responsible organisation)

**`HistoricalWHOISVersionsToObjectAttributes.py`**: this script will retrieve a limited set of attributes of a Historical WHOIS record of a RIPE Database object. Only the most relevant attributes will be fetched. _You can adjust this to your likings._

## 3. Create the Local Transforms in Maltego Classic
The creation of Local Transforms is explained in the following section of the [Maltego User Guide](https://docs.paterva.com/en/user-guide/ribbon-menu/transforms-tab/#local-transforms)

Now create the following Local Transforms:

1.
* **Local Transform**: `RIPE IP number to Historical WHOIS records`
* **Input**: `IPv4 Address`
* **Command line**: `<path to Python>` e.g. /usr/bin/python
* **Command parameters**: `GetHistoricalWHOISVersions.py`
* **Working Directory**: `<Maltego Local Transform directory>`

2.
* **Local Transform**: `RIPE AS number to Historical WHOIS records`
* **Input**: `AS`
* **Command line**: `<path to Python>` e.g. /usr/bin/python
* **Command parameters**: `GetHistoricalWHOISVersions.py` **`AS`**
* **Working Directory**: `<Maltego Local Transform directory>`

3.
* **Local Transform**: `RIPE WHOIS Organisation to Historical WHOIS records`
* **Input**: `WHOIS Organization`
* **Command line**: `<path to Python>` e.g. /usr/bin/python
* **Command parameters**: `GetHistoricalWHOISVersions.py` **`ORG`**
* **Working Directory**: `<Maltego Local Transform directory>`

4.
* **Local Transform**: `RIPE WHOIS Maintainer to Historical WHOIS records`
* **Input**: `WHOIS Maintainer` _(this is one of the custom entities you've created)_
* **Command line**: `<path to Python>` e.g. /usr/bin/python
* **Command parameters**: `GetHistoricalWHOISVersions.py` **`MNT`**
* **Working Directory**: `<Maltego Local Transform directory>`

5.
* **Local Transform**: `Historical WHOIS records to Objects [RIPE database only]`
* **Input**: `Historical WHOIS record` _(this is one of the custom entities you've created)_
* **Command line**: `<path to Python>` e.g. /usr/bin/python
* **Command parameters**: `HistoricalWHOISVersionsToObjectAttributes.py`
* **Working Directory**: `<Maltego Local Transform directory>`

# Other scripts

This repository contains some other scripts that can be used for specific Maltego Local Transforms.
`more to come`

# Disclaimer

I'm not a coder, so the code might need some improvements. 
This code is part of an MSc project; it's not production grade, and there is currently no official support.
However, let me know if you've found bugs, have feature requests, or want to participate in this small project.