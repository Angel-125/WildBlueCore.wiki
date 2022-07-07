            
This module represents an equippable cargo item that appears as a 3D model on the kerbal. When equipping the item, this part module can also activate one or more part modules on the kerbal that provide various abilities. For example, an item can activate the ModuleEVAOverrides to improve the kerbal's swim speed. The activated part modules are defined in KERBAL_EVA_MODULES config nodes. You can have more than one ModuleWearableItem part module per cargo part.
            
            
> #### Example
```

               MODULE
               {
                    name = ModuleWearableItem
                    
                    // ID of the module. This should be unique within the part.
                    moduleID = SCUBA Tank
                    
                    // Where to place the item, such as on the back of the kerbal, the end of the backpack. etc.
                    // back: The back of the kerbal.
                    // backOrJetpack: The back of the kerbal, or the back of the jetpack if the kerbal is carrying a jetpack.
                    // leftFoot: The left foot of the kerbal.
                    // rightFoot: The right foot of the kerbal.
                    bodyLocation = back
                    
                    // Name of the high-level anchor transform. This will follow the bodyLocation bone as it moves.
                    anchorTransform = scubaTank
                    
                    // Name of the 3D model. This will be rotated and positioned relative to the anchorTransform.
                    meshTransform = tankMesh
                    
                    // Position offset of the meshTransform
                    positionOffset = 0.0000, 0.0200, 0.0900
                    
                    // Position offset of the meshTransform when the kerbal has a jetpack.
                    // Requires equipLocation = backOrJetpack
                    positionOffsetJetpack = 0,0,0
                    
                    // Rotation offset of the meshTransform
                    rotationOffset = -70.0000, 0.0000, 0.0000
                    
                    // Name of the part modules to enable on the kerbal when you equip the wearable item.
                    // Separate names with a semicolon.
                    evaModules = ModuleEVADiveComputer
               }
            
```

            
        
## Fields

### moduleID
ID of the module. This should be unique to the part.
### bodyLocation
Where to place the item, such as on the back of the kerbal, the end of the backpack. etc.
### anchorTransform
Name of the high-level anchor transform. This will follow the bodyLocation bone as it moves.
### meshTransform
Name of the 3D model. This will be rotated and positioned relative to the anchorTransform.
### positionOffset
Position offsets
### positionOffsetJetpack
Position offset that is used when the kerbal has a jetpack in addition to the wearable item. Requires bodyLocation = backOrJetpack
### rotationOffset
Rotation offsets in degrees
### evaModules
Name of the part modules to enable on the kerbal when you equip the wearable item. Separate names with a semicolon.

