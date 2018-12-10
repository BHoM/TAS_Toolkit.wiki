
* TSDDocument
* SimulationData 
* GetBuildingData, GetCoolingDesignData(0), GetHeatingDesignData(0)
* GetAnnualBuildingResult, GetZoneData   
<br>

* GetZoneData
* GetAnnualZoneResult   
<br>

* GetZoneData
* GetSurfaceData
* GetAnnualSurfaceResult


**Victoria here additioanl data I found**
Enums for results

`tsdBuildingArray`
        `externalHumidity = 1,`
        `externalTemperature = 2,`
        `globalRadiation = 3,`
        `diffuseRadiation = 4,`
        `windSpeed = 5,`
        `windDirection = 6,`
        `heatingProfile = 7,`
        `coolingProfile = 8,`
        `additionProfile = 9,`
        `removalProfile = 10,`
        `cloudCover = 11`

`tsdZoneArray`
        `dryBulbTemp = 1,`
        `MRTemp = 2,`
        `resultantTemp = 3,`
        `sensibleLoad = 4,`
        `heatingLoad = 5,`
        `coolingLoad = 6,`
        `solarGain = 7,`
        `lightingGain = 8,`
        `infVentGain = 9,`
        `airMovementGain = 10,`
        `buildingHeatTransfer = 11,`
        `externalConductionOpaque = 12,`
        `externalConductionGlazing = 13,`
        `occupantSensibleGain = 14,`
        `equipmentSensibleGain = 15,`
        `humidityRatio = 16,`
        `relativeHumidity = 17,`
        `occupancyLatentGain = 18,`
        `equipmentLatentGain = 19,`
        `latentLoad = 20,`
        `latentRemovalLoad = 21,`
        `latentAdditionLoad = 22,`
        `vapourPressure = 23,`
        `pollutant = 24,`
        `pressure = 25,`
        `infiltration = 26,`
        `ventilation = 27,`
        `zoneApertureFlowIn = 28,`
        `zoneApertureFlowOut = 29,`
        `izamIn = 30,`
        `izamOut = 31`

`TSDSurfaceArray`
        `InternalTemperature = 1,`
        `ExternalTemperature = 2,`
        `InternalSolarGain = 3,`
        `ExternalSolarGain = 4,`
        `ApertureFlowIn = 5,`
        `ApertureFlowOut = 6,`
        `InternalCondensation = 7,`
        `ExternalCondensation = 8,`
        `InternalConduction = 9,`
        `ExternalConduction = 10,`
        `ApertureOpening = 11,`
        `InternalLongWave = 12,`
        `ExternalLongWave = 13,`
        `InternalConvection = 14,`
        `ExternalConvection = 15,`
        `InterCondensation = 16`