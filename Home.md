[`ApplyIf`](ApplyIf)

ApplyIf[f,g,x] applies g to x if f[x] is True.

[`ConceptBroaden`](ConceptBroaden)

ConceptBroaden[entity,depth] recursively climbs the Concept hierarchy until it hits the terminal Concept 'Entity' or after depth dives. Returns a list of Broader Concepts at each level.

[`ConceptDepth`](ConceptDepth)

ConceptDepth[entity] computes the distance to the root of the Entity tree.

[`ConceptDistance`](ConceptDistance)

ConceptDistance[entitya,entityb] determines the distance in 'concept steps' between concept a and b.

[`EntityPropertiesDataset`](EntityPropertiesDataset)

EntityPropertiesDataset[entity] does its best to list all the properties associated with the entity object supplied.

[`FPBuildString`](FPBuildString)

FPBuildString[path] returns the current build number as a string.

[`FPImageIdentify`](FPImageIdentify)

FPImageIdentify[image,n] does the standard image identify returnig n (default 5) items and its probabilities.

[`FPVersionBumpBuild`](FPVersionBumpBuild)

FPVersionBumpBuild[path] updates the build number in the version json file.

[`FPVersionInformation`](FPVersionInformation)

FPVersionInformation[path] gives an association with my primitive home grown versioning system.

[`FPVersionString`](FPVersionString)

FPVersionString[path] returns the current build as a string. the option "Build->True" adds the build number to the end of the string.

[`FPWriteVersionInformation`](FPWriteVersionInformation)

FPWriteVersionInformation[path,vi] takes a version information structure and writes it out. At this point it doesn't validate its structure.

[`PropertiesAvailability`](PropertiesAvailability)

PropertiesAvailability[object] returns the {available, unavailable} properties for an object.

[`PropertiesDataset`](PropertiesDataset)

PropertiesDataset[object] returns a TableForm of the available properties for object.

[`Spelunk`](Spelunk)

Spelunk[symbol] will discover the definition of symbol. Underlined symbols in the output are clickable.

[`UpdatePacletFile`](UpdatePacletFile)

UpdatePacletFile[ppath,vpath] writes a new PacletInfo file based on the current version and build in the FP version.json system.

[`$MachineAddressesExternal`]($MachineAddressesExternal)

$MachineAddressesExternal gives the IP address of this machine as seen by the outside world.

