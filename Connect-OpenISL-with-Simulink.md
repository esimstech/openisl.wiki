The article below gives a step by step guide to use OpenISL within the Simulink design and simulation tool.

# Prerequisite

* Versions of Simulink : R2024b or higher versions. OpenISL has been tested with the R2024b version. But even if was not tested, the Simulink connector code can be compiled with older versions like R2020a or higher versions.
* Before starting Simulink, the environment variable `PATH` must be updated with `<OpenISL installation path>\bin\x64` for Simulink 64 bits versions or `<OpenISL installation path>\bin\x86` for Simulink 32 bits versions.
* Once Matlab/Simulink started, update the Matlab path with `<OpenISL installation path>\bin\x64` or `<OpenISL installation path>\bin\x86`. Use the Matlab command : `path('<OpenISL installation path>\bin\x64', path)`
  
<img width="572" height="193" alt="matlab_01" src="https://github.com/user-attachments/assets/c753ad97-5a02-4282-b381-cedd992b39de" />
  
***Note*** : We recommend to create a script to set the environment variable and starts Simulink.  
  
Below is a script example:
```
@echo off
set OPENISL_PATH=<OpenISL installation path>
set MATLAB_PATH=<Matlab/Simulink installation path>

set PATH=%OPENISL_PATH%\bin\x64;%PATH%
"%MATLAB_X64_PATH%\bin\matlab.exe" /r "path('%OPENISL_PATH%\bin\x64', path);"
```

# OpenISL components for Simulink

OpenISL provides Simulink blocks available from the *Simulink library browser* to make easier the connection with models.  
  
<img width="409" height="403" alt="simulink_01" src="https://github.com/user-attachments/assets/d7c92314-a594-4160-b787-fc18fe408907" />

The OpenISL Simulink library is divided in 2 folders corresponding to 2 different ways to connect a model with OpenISL:  
* `Multiple Connectors`: each model input/output must be connected to either an `isl_input` block (data to receive from the co-simulation bus) or an `isl_output` block (data to transmit to the co-simulation bus). Moreover OpenISL must be configured using the block `isl_parameters`. This block must be instantiated only once per model. For each block, parameters must be set :
    * `isl_parameters`:
        * Parameter `XML file`: the OpenISL XML configuration file (should be located in the Simulink model folder).
        * Option `Do not connect ISL`: if the option is enabled, the model won't connect to OpenISL during the simulation.

    <img width="424" height="253" alt="simulink_02" src="https://github.com/user-attachments/assets/8421a225-6a4f-4619-a4a6-a74360b633e3" />

    * `isl_input`:
        * Parameter `Set step size`: If the parameter is enabled, the parameter `Step size` must be set. If not enabled, the step size will be computed by Simulink.
        * Parameter `Step size` (only displayed if the parameter above is enabled): The step size is the period used to synchronize the input. 
        * The name of the block must be set, and must be the same at the identifier defined in the OpenISL XML configuration file.

    <img width="607" height="317" alt="simulink_03" src="https://github.com/user-attachments/assets/c3b5ef18-8f19-479b-ac0e-2f2e3c20ec49" />

    * `isl_output`: 
        * Parameter `Set step size`: If the parameter is enabled, the parameter `Step size` must be set. If not enabled, the step size will be computed by Simulink.
        * Parameter `Step size` (only displayed if the parameter above is enabled): The step size is the period used to synchronize the output. 
        * Parameter `Initial step`: The initial step is used to set a fixed step of synchronization with OpenISL at the beginning of the simulation.
        * The name of the block must be set, and must be the same at the identifier defined in the OpenISL XML configuration file.

    <img width="581" height="331" alt="simulink_04" src="https://github.com/user-attachments/assets/3d38705f-ec72-4e4d-96ae-432bdcfe202d" />

* `One Connector`:
  * `isl_connect`: a unique block to connect all model variables to share with OpenISL. The OpenISL XML configuration should exist before using the block.
    * Parameter `XML file`: the OpenISL XML configuration file (should be located in the Simulink model folder).
    * Option `Do not connect ISL`: if the option is enabled, the model won't connect to OpenISL during the simulation.
    * Parameter `Initial step`: The initial step is used to set a fixed step of synchronization with OpenISL at the beginning of the simulation.

    <img width="583" height="459" alt="simulink_05" src="https://github.com/user-attachments/assets/5b8d89bc-6ab4-4e2d-b99f-3f1839b1dcba" />

    * ***Note:*** If the block is able to read the XML file, the number of inputs and outputs should be updated, and should reflect the number of I/Os set in the XML file.

    <img width="222" height="143" alt="simulink_06" src="https://github.com/user-attachments/assets/ee69fa2a-6937-4a18-86c7-53e7f969d27a" />

    * ***Note:*** The *One connector* block avoid deadlock of the simulation when direct dependencies are present between OpenISL inputs and outputs.
  
# Connect the model

1. Start Matlab
2. Open the Simulink model to connect to OpenISL
  
  <img width="289" height="209" alt="simulink_07" src="https://github.com/user-attachments/assets/ac4372fc-96aa-42ac-9756-ad6a78233d82" />
    
3. Open the *Simulink library browser*. Drag and drop the OpenISL blocks.
  
  <img width="746" height="291" alt="simulink_08" src="https://github.com/user-attachments/assets/6aa4746c-859d-4cbe-9c53-3cd19a47042b" />
    
4. Configure the OpenISL blocks: set a name on inputs and outputs OpenISL blocks, and set the XML file within the *ISL parameters block* (see in the section above for more information).
5. Connect the OpenISL inputs and outputs to the model.
  
  <img width="712" height="315" alt="simulink_09" src="https://github.com/user-attachments/assets/8ce76052-2733-491f-86e8-1096b9a28ada" />

# Configure OpenISL

OpenISL requires a configuration file to connect the model variables to the co-simulation nodes. Below is an example of configuration file.  
Read the Wiki page [*How OpenISL works*](https://github.com/esimstech/openisl/wiki/How-OpenISL-works) for more information.
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Model>
  <Information
    name="ControlSystem"
    id="{8c4e810f-3df3-4a00-8276-176fa3c9f003}"
    type="MAT">
  </Information>

<Cosimulation
	session="islsession"
  starttime="0.0"
  endtime="4.0"
  stepsize="0.008">
</Cosimulation>

<Variables>
  <Variable name="Sent command" id="Command" connectid="commandnode" causality="output">
    <Real initialvalue="0.0"/>
  </Variable>
  <Variable name="Speed reference" id="ReferenceSpeed" connectid="refspeednode" causality="input">
    <Real initialvalue="0.0"/>
  </Variable>
  <Variable name="Measured speed" id="MeasuredSpeed" connectid="speednode" causality="input">
    <Real initialvalue="0.0"/>
  </Variable>
</Variables>

</Model>
```
