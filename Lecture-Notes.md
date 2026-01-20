Simple Network Management Protocol- SNMP
- Usually the least common denominator for Network Management.
- A community string is basically a password, sent in clear text & defaulted to "public", is used to access Read-Only resources.
- Version 3 Supports Encryption, but many legacy devices do not support v3.

Database Driven

Three Components
- Managed Device
- SNMP Service/Agent (Runs on the Device)
- Network Management System

Management Information Base (MIB)
- Contains a hierarchical list of Object Identifiers (OIDs)
-SNMPs Complaint systems map OIDs to system parameters such that someone can query the system location OID on multiple devices and the device will know which data to return.

Example
- pfSense supports SNMP
- When enabled, it will listen for requests to port 161/UDP.
- An external system (typically a management system) will use an SNMP client to query fw01 for SNMP based information.
- This is a Client->Server Pull Method. (SNMP Get/Set Requests)

An alternative is to set a condition on the SNMP enabled device, where when a certain threshold is reached (ex: CPU temperature)
- The device will send an SNMP Trap to a management system listening on UDP/162 for a more proactive response.
- SNMP Trap/Inform

The Lab

SNMP Agents
-Enable existing SNMP agent on fw01
- Configure a management system to launch SNMP queries (nmon01)
- Install SNMP agents on ad01 and web01.
- Command line tests.

