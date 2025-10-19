# Introduction

OpenISL is an API natively developped in C++ used to enable dynamic data exchange on coupled numerical simulations using multiple methods of synchronization depending on the simulation software constraints and depending the contextual aspect of use.  

OpenISL provides an agent based modeling approach of the co-simulation.  

![image](https://github.com/user-attachments/assets/d7c01ebb-f837-4634-96ea-0a5de8357077)  

OpenISL is a combination of independent synchronization nodes (blue circles) connected on simulation instances (grey clouds) via connectors (purple bullets).  
* A simulation instance is the model simulates in its native environment (Simulink, OpneModelica, ... or simple C code).
* A connector is a bridge (often developed as dynamic library) between the native variables of the model and the OpenISL data transmitted via the nodes. For this purpose, OpenISL provides an API in various programming languages (C++, Java, Python, ...).
* A node is a point of connection synchronizing transmitted data between the producer and the consumers. This is typically the core of OpenISL. The developement uses IPC (Inter Process Communication) technics (shared memories, semaphores, etc...).  

The synchronisation is the complex part of the OpenISL core. It allows different modes (discrete, continuous, different time steps, etc...) like it is illustrated below.

<img src="https://github.com/user-attachments/assets/0006c82d-d8ee-4550-b94d-4fa1b9360dbe" height=250>  

# How to connect with OpenISL?

2 steps are required to connect a model and its simulation environment with OpenISL:
1. Identify the model variables and connect them to OpenISL connectors (or ports). OpenISL connectors are generally provided in the native environment of the model simulation/design tool. This steps is explained in the ***Connect OpenISL*** pages of this Wiki (example: [Connect OpenISL with Simulink](https://github.com/esimstech/openisl/wiki/Connect-OpenISL-with-Simulink)).  
    Example of connectors in Simulink:  

    <img width="409" height="403" alt="simulink_01" src="https://github.com/user-attachments/assets/d7c92314-a594-4160-b787-fc18fe408907" />

2. Build the OpenISL XML configuration file. To summarize, this file contains a description of the black box: simulation environment, plus the model, plus the connectors (links to model variables) shared on the OpenISL core. The section below explains how build this configuration file.
3. Prepare the scripts to run the different simulations involved in the co-simulation. For more information on this topic, open an example available in the project: [OpenISL examples](https://github.com/esimstech/openisl-examples).

# Build the XML configuration file

The section explains the structure of the file based on an simple example.  

***Note:*** Future work is already defined to automatically or interactively build the XML configuration file.  

Below is an example of a Simulink model connected to OpenISL connectors:  
  
<img width="712" height="315" alt="simulink_09" src="https://github.com/user-attachments/assets/8ce76052-2733-491f-86e8-1096b9a28ada" />  
  
The OpenISL XML configuration corresponding to the model above is explained in details below:  
  
The XML file is encoding in ISO-8859-1 (latin).
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
```

The couple simulation/model black box is encapsulated the `Model` XML tag.  
The first block named `Information` described the instance:
* `name`: must be the name of the model.
* `id`: is a general unique identifier (GUID)
* `type`: is an acronym of a maximum of 4 uppercase letters identifying the simulation environment: MAT (for Matlab or Simulink), OM (for OpenModelica), etc...
```xml
<Model>
  <Information
    name="ControlSystem"
    id="{8c4e810f-3df3-4a00-8276-176fa3c9f003}"
    type="MAT">
  </Information>
```

The XML tag `Cosimulation` described how to connect the model simulation with OpenISL:
* `session`: is the identifier of the OpenISL session. It must be the same for all simulated models which want to exchange with this model. Multiple OpenISL sessions can run in parallel.
* `starttime`: is the start time of the simulation.
* `endtime`: is the end time of the simulation.
* `stepsize`: is the synchronisation step time used to exchange data with other connected models.
```xml
<Cosimulation
  session="islsession"
  starttime="0.0"
  endtime="4.0"
  stepsize="0.01">
</Cosimulation>
```

Inputs and outputs of the model which are connected to OpenISL are defined in the `Variables` XML tag.
```xml
<Variables>
```

Each OpenISL input/output available in the model (see the picture above) is described by a `Variable` in the XML configuration file.
```xml
  <Variable name="Sent command" id="Command" connectid="commandnode" causality="output">
    <Real initialvalue="0.0"/>
```

A variable definition must include the attributes below:
* `id`: the identifier of the variable is the same id as the one used to instantiate the OpenISL connector within the model.
* `name`: the name is a label more descriptive of the variable to connector.
* `connectid`: is the node identifier. This identifier is shared between the configuration files to connect 2 variables. This is a common unique identifier.
* `causality`: identify if the variable is an `input` or an `output`.
```xml
  </Variable>
  <Variable name="Speed reference" id="ReferenceSpeed" connectid="refspeednode" causality="input">
```

The tag defines the type of the variable: `Real`, `Integer`, `Boolean` or `String`. Initial values are optionally set using the attribute `initialvalue`.
```xml
    <Real initialvalue="0.0"/>
```

Additional variables.
```xml
  </Variable>
  <Variable name="Measured speed" id="MeasuredSpeed" connectid="speednode" causality="input">
    <Real initialvalue="0.0"/>
  </Variable>
</Variables>
```

The closing tag for the black box.
```xml
</Model>
```
