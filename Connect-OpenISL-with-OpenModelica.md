The article below gives a step by step guide to use OpenISL within the OpenModelica design and simulation tool.

# Prerequisite

* Versions of OpenModelica : 1.20 or higher versions. OpenISL has been tested with version 1.20. But even if was not tested, the OpenModelica connector should be compatible with older versions.
* Before starting OpenModelica, the environment variable `PATH` must be updated with `<OpenISL installation path>\bin\x64` for 64 bits versions or `<OpenISL installation path>\bin\x86` for 32 bits versions of the tool.
* Once OpenModelica started, open the *Options* dialog box (menu *Tools->Options*):
  * From the left panel, select *Libraries*.
  * Add the OpenISL modelica library in the *user libraries* field. The path to add is: `<OpenISL installation path>/connect/openmodelica/OpenISL/package.mo`. Click **OK** to save the options, and close the window.
  
<img width="1042" height="356" alt="openmodelica_01" src="https://github.com/user-attachments/assets/c06fde86-b287-4ef0-bd90-1e1ebe72c111" />
  
***Note*** : We recommend to create a script to set the `PATH` environment variable and starts OpenModelica.  
  
Below is a script example:
```
@echo off
set OPENISL_PATH=<OpenISL installation path>
set OPENMODELICA_PATH=C:\Software\OpenModelica1.20.0-64bit

set PATH=%OPENISL_PATH%\bin\x64;%PATH%
start "" %OPENMODELICA_PATH%\bin\OMEdit.exe
```

# OpenISL components for OpenModelica

OpenISL provides OpenModelica blocks available from the library browser to make easier the connection with models.  
  
<img width="183" height="245" alt="openmodelica_02" src="https://github.com/user-attachments/assets/a73a415a-cc9b-45a5-ab93-98ab88f5bd65" />

The OpenISL OpenModelica library includes an input block (`ISLRealIn`), an output block (`ISLRealOut`) and a block to configure OpenISL (`ISLParameter`):  
* `ISLParameter`:
  * Parameter `XMLFile`: must define the OpenISL XML configuration file name (should be located in the OpenModelica model folder). The XML file name shall be prefixed by the name of the OpenModelica model followed by a `/` character.
  * Parameter `ISLSession`: must define the OpenISL session to connect with (overwrite the attribute `session` in the XML file).

  <img width="787" height="418" alt="openmodelica_03" src="https://github.com/user-attachments/assets/7f1a0686-f35c-424a-bd62-994615498a20" />

* `ISLRealIn`:
  * Parameter `VarName`: set the identifier used by OpenISL. It must be the same at the identifier defined in the OpenISL XML configuration file.
  * Parameter `IsFixedStep`: set to *true*, data will updated only every OpenISL time step (attribute `stepsize` defined the XML configuration file).

  <img width="577" height="422" alt="openmodelica_04" src="https://github.com/user-attachments/assets/de4f6ff4-7110-4f6d-8998-54469c826e8f" />

* `ISLRealOut`:
  * Parameter `VarName`: set the identifier used by OpenISL. It must be the same at the identifier defined in the OpenISL XML configuration file.
  * Parameter `IsFixedStep`: set to *true*, data will updated only every OpenISL time step (attribute `stepsize` defined the XML configuration file).

  <img width="597" height="421" alt="openmodelica_05" src="https://github.com/user-attachments/assets/b688f934-452b-46e0-90fc-fba6a4269ae2" />
  
# Connect the model

1. Start OpenModelica
2. Open the OpenModelica model to connect to OpenISL
  
  <img width="707" height="407" alt="openmodelica_06" src="https://github.com/user-attachments/assets/847cc02e-a962-4cdd-95f4-5cb33404203b" />
    
3. From the library browser (left panel). Drag and drop the OpenISL blocks.
  
  <img width="725" height="421" alt="openmodelica_07" src="https://github.com/user-attachments/assets/bfac3354-62e5-4e1f-98cb-52694d130216" />
    
4. Configure the OpenISL blocks: set a name (`VarName`) on inputs and outputs OpenISL blocks, and set the XML file within the *ISL parameters block* (see in the section above for more information).
5. Connect the OpenISL inputs and outputs to the model.
  
  <img width="707" height="408" alt="openmodelica_08" src="https://github.com/user-attachments/assets/f94165ed-db5a-41a0-a174-70d4331d8487" />

# Configure OpenISL

OpenISL requires a configuration file to connect the model variables to the co-simulation nodes. Below is an example of configuration file.  
Read the Wiki page [*How OpenISL works*](https://github.com/esimstech/openisl/wiki/How-OpenISL-works) for more information.
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Model>
  <Information
    name="PlantSystem"
    id="{9d4e810f-3df3-ed00-8294-254fa3c9f004}"
    type="OM">
  </Information>

<Cosimulation
	session="islsession"
  starttime="0.0"
  endtime="4.0"
  stepsize="0.008">
</Cosimulation>

<Variables>
  <Variable name="Received command" id="PIDCommand" connectid="commandnode" causality="input">
    <Real initialvalue="0.0"/>
  </Variable>
  <Variable name="Speed reference" id="SpeedRef" connectid="refspeednode" causality="output">
    <Real initialvalue="0.0"/>
  </Variable>
  <Variable name="Measured speed" id="SpeedSensor" connectid="speednode" causality="output">
    <Real initialvalue="0.0"/>
  </Variable>
</Variables>
```
