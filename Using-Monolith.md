# Examples

If you hate reading documents and just want to see some code check out the [device emulator](https://github.com/monolith-network/tools/tree/main/device_emulator). This application does everything detailed here in `C++` leveraging the [crate](https://github.com/monolith-network/crate) library.

# Terminology 

## Nodes vs Controllers

The terminology of `nodes` and `controllers` is as such: nodes represent a single entity that can have 1 or more sensors that report data to the monolith while controllers are a single entity that have 1 or more devices that can be controlled in response to sensor readings as-per a rules file given in the monolith config.

## Registrar

Mentions of a `registrar` relates to the database used that saves known nodes and controllers

## Alerts

The monolith application can be setup with twilio to send notificatione. [more here](https://github.com/monolith-network/docs/blob/main/monolith.md/#rules-script)

## Actions

Physical responses scripted in response to telemetry [more here](https://github.com/monolith-network/docs/blob/main/monolith.md/#rules-script)

## Rules Script

[As detailed here](https://github.com/monolith-network/docs/blob/main/monolith.md/#rules-script) the rules script is how we can take in readings from nodes and issue actions to controllers and alerts to users. This script is given in the monolith configuration file and can be reloaded via a [telnet connection](https://github.com/monolith-network/docs/blob/main/monolith.md/#monolith) to monolith at runtime.

# Registration

For all endpoints offered up by the registrar [check out the docs](https://github.com/monolith-network/docs/blob/main/monolith.md/#registrar).

## Nodes

Monolith will ignore all submitted metrics that don't come from a node that it has registered, so naturally, the first step is to register a node. 
While the `crate` and `pycrate` repos can be used to help register the node, as long as the node is submitted to the monolith endpoint `/registrar/add/<id>/<encoded_node>` where the `encoded_node` is formatted in `node_v1` formatting as [detailed here](https://github.com/monolith-network/docs/blob/main/data_formatting/node_v1_formatting.md), the node will be recognized. 

Registered nodes exist across application restarts as they are logged to a database file. 

## Controllers

Only if a controller is registered with monolith can the rules script call on them to respond to some given telemetry. Just like nodes, there is [an encoding](https://github.com/monolith-network/docs/blob/main/data_formatting/controller_v1_formatting.md) that the registrar can take in register the controller at the add endpoint: `/registrar/add/<id>/<encoded_controller>`. 

Registered controllers exist across application restarts as they are logged to a database file. 

# Telemetry submission

Submitting and retrieving data is best [detailed here](https://github.com/monolith-network/docs/blob/main/data_formatting/reading_v1_formatting.md). 
