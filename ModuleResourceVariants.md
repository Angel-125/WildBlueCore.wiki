            
A small helper class to update a part's resources when a part variant is applied. ModulePartVariants defines one or more VARIANT config nodes, and each node can have a EXTRA_INFO within its config. EXTRA_INFO uses key/value pairs to define its data. For example: 
```
EXTRA_INFO 
{
    resourceName = Graviolium 
    maxAmount = 500 
}
```
ModuleResourceVariants recognizes the following: 

**resourceName**: The name of a single resource to modify on the part. 

**amount**: The new amount of resource that will be applied to the part's resource. This can only happen in the VAB/SPH. 

**maxAmount**: The new maximum amount of resource that will be applied to the part's resource. This can happen both in the VAB/SPH and in flight. 

**packedVolumeLimit**: If the part has a ModuleInventoryPart, then its storage limit will be updated. Similarly, if the part has a WBIOmniStorage part module, then its maximum storage volume will be updated as well. 

**volumeMultiplier**: This only applies to ModuleInventoryPart and WBIOmniStorage. It computes their new storage volume, in liters, by multiplying resourceVolume by volumeMultiplier. 

ModuleResourceVariants can also have its own VARIANT config nodes that will be applied when the part's variant changes. Below is an example: 
```
VARIANT 
{ 
    name = The same name as the name of a VARIANT node found in the part's ModulePartVariants. 
    RESOURCE 
    { 
        resourceName = Snacks 
        amount = 600 
        maxAmount = 600 
    } 
    RESOURCE 
    { 
        resourceName = FreshAir 
        amount = 60 
        maxAmount = 60 
    } 
}
``` 

Currently, ModuleResourceVariants only supports one or more RESOURCE nodes.
        
## Fields

### resourceVolume
Resource volume size, in liters, per unit of volume. When the extra info in onPartVariantApplied contains volumeMultiplier, resource and inventory part modules will be updated to reflect the change. In such a case, the new storage volume will be resourceVolume * volumeMultiplier.

