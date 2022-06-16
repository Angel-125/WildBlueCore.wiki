            
This module modifies the statistics of the kerbal that equips a cargo part that has a ModuleWearableItem part module. It can adjust the kerbal's swim speed, buoyancy, and maximum pressure, as well as other statistics. Overrides are defined by EVA_OVERRIDES config nodes that are placed in the wearable cargo part's config file. EVA_OVERRIDES is placed at the same level as a MODULE config node.
        
## Fields

### buoyancyOverride
The buoyancy override
### evaOverrideParts
These inventory parts contain eva overrides that are specified by EVA_OVERRIDES nodes.
## Methods


### OnInactive
Overrides OnInactive. Called when an inventory item is unequipped and the module is disabled.

### OnActive
Overrides OnActive. Called when an inventory item is equipped and the module is enabled.

