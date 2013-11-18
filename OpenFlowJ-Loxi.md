# Overview

OpenFlowJ-Loxi is the Java artifact of Loxigen. It exposes the OpenFlow protocol through a version-agnostic, fluent Java API. 

# Architecture

*  OpenFlow Messages and other concepts (Matches, Actions, Instructions etc.) are exposed as version-agnostic Interfaces (the API exposes the _union_ of the functionality available in OF1.0-OF1.3).
   * version specific implementations are hidden from the user, and exposed/created through OFFactory.
* Value Types (static concepts) like IP address, Mac Address, Ports etc. are exposed as instance-controlled immutable objects (pattern: OFPort.of(123) ).
* Both messages and Value types are immutable - Builders are available to gradually build those objects.

<img src="https://raw.github.com/wiki/floodlight/loxigen/figures/interfaces-value-types.png" width=300/>
![Messages and Value Types](https://raw.github.com/wiki/floodlight/loxigen/figures/interfaces-value-types.png)
![Message Interfaces and Implementations](https://raw.github.com/wiki/floodlight/loxigen/figures/interfaces-classes.png)
