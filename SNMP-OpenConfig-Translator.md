Most network devices make it possible to extract some data from them via SNMP. SNMP is therefore a great way to bring third-party device data into CloudVision. So we built a system for translating SNMP data to the OpenConfig-modeled data that CloudVision can use. The system can perform certain translations already, and is designed to make it simple to add new translation.

The translator contains three parts, split into three Go packages.

# snmpoc
The `snmpoc` package provides a `Translator` type that translates from SNMP data to OpenConfig data and streams that data out over a gNMI interface. It contains a set of mappings from SNMP OIDs to OpenConfig paths, and allows users to specify a set of desired OpenConfig paths. From those paths, it uses its mappings to determine what data to try to pull from a target device, and translates any data it receives into valid OpenConfig-modeled data.

The mappings, included in `mappings.go`, leverage SNMP's tabular structure by implementing standard conversions for a whole table, with the mapping logic for a given OID to corresponding OpenConfig path typically comprising just a line or so of code.

A given OpenConfig path may also have an ordered list of mappings. In practice we've found that since different devices support different MIBs (e.g., LLDP-MIB vs. LLDP-V2-MIB), and MIBs implementations are often different from device to device, we may need to cycle through a series of mappings until hitting on one that works.

# pdu
The `pdu` package implements a queryable store for SNMP data. It allows users to add SNMP data units (PDUs) and then query for that data in flexible ways, such as by index value.

# smi
The `smi` package contains a Go-language SMI parser and queryable datastore. A user provides a set of MIBs to parse and then can query into the resulting parse tree by numeric or text OID.