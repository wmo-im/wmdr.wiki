## Information model of WIGOS metadata (v2021-06-12)
The information of WIGOS is a profile of ISO/OGC Observations and Measurements (O&M). It models an observation (understood to be either an individual observation or a set of observations) as a combination of various aspects of an observation that may influence the result, combined below using an operator 'x'. 

NB: The information model of WIGOS is evolving. Specifically, the desire to normalize the list of [observedVariableAtmosphere](http://codes.wmo.int/wmdr/ObservedVariableAtmosphere) (and other parts for the other domains), while remaining compatible with O&M has led to some discussion. This has proven to be most challenging for observations relating to particles in the atmosphere.  

The current focus of WG-ACV are the aspects marked in **bold**.

* observation = featureOfInterest x observedProperty x properties_of_observation x procedure
* featureOfInterest = domain = {Atmosphere|Terrestrial|Earth|Ocean|Outer Space} - NB: See [#277](https://github.com/wmo-im/wmds/issues/277) for discussion.
* **observedProperty = variable x matrix** 
* **matrix** = the specific physical phase of interest for the observation - NB: See [#278](https://github.com/wmo-im/wmds/issues/278) for discussion.
* **variable** = biogeochemical species or physical quantity
* **properties_of_observation** = geometry x **particleSizeRange** x sizing methodology x pressure x temperature x humidity x wavelength/frequency
* geometry = {point|line|area|volume|vertical profile|total column} as defined in [Geometry](http://codes.wmo.int/wmdr/Geometry)
* **particleSizeRange** - see [#270](https://github.com/wmo-im/wmds/issues/270) for discussion.
* procedure = **sampling** x processing x **reporting**
* sampling = sampling_strategy (needs further discussion)
* processing = sample_treatment x method x method_details x instrument (x operator)
* method = bio/physico/chemical principle used to make the observation
* method_details = free text describing specifics of the method of observation
* instrument = manufacturer x model x serial number
* operator = an individual involved in making the observation
* reporting = pressure x temperature x humidity x unit x ... 

---
