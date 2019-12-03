CloudVision is Arista's platform for network automation, visibility, and security.

It was built with the goal of providing applications everything they need to produce deep insights across many network devices. To do so, it streams the state of all systems under management in real time through an analytics pipeline and into a database for historical retrieval. CloudVision has a modern scale-out database architecture with end-to-end streaming. It is designed as a set of microservices orchestrated under Kubernetes, but packaged as a turn-key solution so that it is accessible to any customer.

CloudVision applications are built on top of a suite of modern network management APIs: gRPC, gNMI, and OpenConfig. OpenConfig is an industry effort driven by network operators to define standard models for network devices, and is the clear choice for modeling network state in CloudVision for external consumption. OpenConfig is the standardized data model for device data in CloudVision, supplemented with Arista data models to build the complete state of the network. The EOS streaming telemetry agent in EOS and the Device SDK are built on top of [gNMI](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md), a standard gRPC network management interface that provides read, write, and subscribe semantics for network devices.

The nice thing about this open architecture is that it makes it straightforward to build northbound and southbound CloudVision integrations.

Initially, most of the code in this repository is aimed at enabling such integrations. See the [[Device SDK Introduction]] page for more information, including examples and tutorials.

For more detail on CloudVision itself, check out the [CloudVision white paper](https://www.arista.com/assets/data/pdf/Whitepapers/CloudVision_WP.pdf).