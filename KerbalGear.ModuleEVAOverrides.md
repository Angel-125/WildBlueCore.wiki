            
This module modifies the statistics of the kerbal that equips a cargo part that has a ModuleWearableItem part module. It can adjust the kerbal's swim speed, buoyancy, and maximum pressure, as well as other statistics. Overrides are defined by EVA_OVERRIDES config nodes that are placed in the wearable cargo part's config file. EVA_OVERRIDES is placed at the same level as a MODULE config node. DO NOT PLACE THIS MODULE IN A PART CONFIG!
            
            
> #### Example
```

            // Adding EVA_OVERRIDES to a part
            PART
            {
                ...
                MODULE
                {
                    name = ModuleWearableItem
                    ...
                    // Be sure to add ModuleEVAOverrides to the list of evaModules, and add EVA_OVERRIDES to the part config to specify the overidden values.
                    evaModules = ModuleEVAOverrides
                }
                
                EVA_OVERRIDES
                {
                    buoyancy = 1.5
                    maxPressure = 90000
                    swimSpeedMultiplier = 2
                }
            }
            
```

            
> #### Example
```

            // ModuleEVAOverrides is added to the baseline KERBAL_EVA_MODULES config node. DO NOT place it in a part config file.
            KERBAL_EVA_MODULES
            {
                MODULE
                {
                    name = ModuleEVAOverrides
                }
            }
            
```

            
        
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

