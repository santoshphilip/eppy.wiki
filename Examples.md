## Get all non-empty objects

This example will show a quick method to grab all objects in the idf. A list of all objects is created each object is queried for a 'Name' attribute. 

working with eppy requires the following imports

```
import eppy
from eppy.modeleditor import IDF
```

To work with the ODF class, the user must specify which version of EnergyPlus is to be used. This is done by passing the iddfile to the IDF argument setiddname. Once set, the pass the IDF class the name of the EnergyPlus input file

```
iddfile = "/usr/local/EnergyPlus-8-0-0/Energy+.idd"
IDF.setiddname(iddfile) # only do this once
idf = IDF("my_energyplus_file.idf")
```

