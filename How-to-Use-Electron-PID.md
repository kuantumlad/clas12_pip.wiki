# Contents

1. [Setting up your Code](#setting-up-your-code)

2. [Implementation in groovy](#implementation-in-groovy)

3. [Advanced Usage](#advanced-usage)

The underlying structure of the code tries to utilize OOP to the fullest extent possible so that the user only supplies basic information for processing events. Below is a flowchart presenting in a diagrammatic way the execution of the underlying structure. 
![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/electron_pid_flowchart.png)

# Setting up your Code

There are several items that need carried out first in order to correctly implement the class responsible for electron pid. 

### 1. Set up run dependencies

As each run has it's own set of parameters that are propagated throughout the code it is important to first initialize the `RunPropertiesLoader` class. 

```javascript
int run_number = 4013;
RunPropertiesLoader run_properties = new RunPropertiesLoader(run_number,"DATA"); 
```

The RunPropertiesLoader constructor calls the following two methods to ensure all variables for that run are initialized.

```javascript
run_properties.loadRunProperties(run_number);
run_properties.setRunProperties();
```

This will take care of setting up the beam energy, current, Faraday Cup status, etc. for use throughout your project.

Secondly, run dependent cut values must be loaded for each run. This is simply done by adding the following lines to your code. It is important to specify which cut level is being used in the second argument of the 'loadRunCuts' method. The possible options are: cut_min, cut_nom, cut_max. 

```javascript
CutLoader cut_loader = new CutLoader(run_number,"DATA","cut_nom");
```

Similarly the CutLoader constructor calls the appropriate methods to ensure all cut parameters are set without the user having to do much other than write the above line in their groovy script.

```javascript
cut_loader.loadRunCuts(run_number,"cut_nom");
cut_loader.setRunCuts();
cut_loader.printRunCuts();
```

### 2. Setting up for Particle Selection
After the run properties are loaded the next step is initializing the ElectronPID class and the associated cuts. This can be done by writing the cuts using the following template from this [link](https://github.com/kuantumlad/clas12_phi/blob/event_refactor/run_db/cut_config.json). The json files is then passed to the `ElectronPID` class constructor. This feature will greatly enhance the understanding of how each cut affect the data. 

```javascript
String my_cuts = "cut_config.json";
ElectronPID find_el = new ElectronPID();
```

User defined cuts are also available by specifying the exact cuts in a JSON file under the 'el_cuts' section. 

### 3. Particle Selection 

Once the run dependencies and electron cuts are initialized within the code, it is time to process a DataEvent. Below is an example of this:

```javascript

HipoDataSource reader = new HipoDataSource(); 
reader.open(in_file);
DataEvent nullevent = reader.getNextEvent(); 
while( reader.hasEvent() ){                                                                                                                                                                                                             
    DataEvent event = reader.getNextEvent();
    
    HashMap<Boolean, int> m_el_result = find_el.getResult(event);
    Particle my_electron = find_el.getParticle(event);

}
```
The return of getResult is a boolean and the index of the electron candidate within the REC::Particle bank. The index can be used to create plots indicating the electron candidate properties with the other banks. Likewise, the user can request a coatjava `Particle` object to be returned by calling the `getParticle(event)` method. Both methods return the most energetic electron in the event that has passed all cuts.
# Implementation in groovy

Below is a link that provides an out of the box working example to better see how all the `RunPropertiesLoader`, ` CutLoader`, and `ElectronPID` classes work together for a simple pid experience. 

[View example script](https://github.com/kuantumlad/clas12_pip/blob/master/pip_example.groovy)

# Advanced Usage