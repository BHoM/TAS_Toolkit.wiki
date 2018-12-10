In TAS object numbering starts from:

- Zone Surfaces, Construction Internal Conditions, TBD Zones, start from 0 
- Materials, Constructions, T3D Zones, TSD Zones, start from 1 

## Enums for TBD Surface Types

        0 = No Type
        1 = Internal Wall
        2 = External Wall
        `windSpeed = 5,`
        `windDirection = 6,`
        `heatingProfile = 7,`
        `coolingProfile = 8,`
        `additionProfile = 9,`
        `removalProfile = 10,`
        `cloudCover = 11`

"0 - No Type";   
"1 - Internal Wall";   
"2 - External Wall";   
"3 - Roof";   
"4 - Internal Floor";   
"5 - Shade";   
"6 - Underground Wall";   
"7 - Underground Slab";   
"8 - Internal Ceiling";   
"9 - Underground Ceiling";   
"10 - Raised Floor";   
"11 - Slab on Grade";   
"12 - Glazing";   
"13 - Rooflight";   
"14 - Door";   
"15 - Frame";   
"16 - Curtain Wall";   
"17 - xxxxxcrushesxxxx";  Null Element   
"18 - Solar/PV panel";   
"19 - Exposed Floor";   
"20 - Vehicle Door";  

## Enums for Internal Gain - Profiles

            ((int)TBD.Profiles.ticI);       // Infiltration
            ((int)TBD.Profiles.ticV);       // Ventilation
            ((int)TBD.Profiles.ticLG);      // Lighting Gain
            ((int)TBD.Profiles.ticOSG);     // Occupancy Sensible Gain
            ((int)TBD.Profiles.ticOLG);     // Occupancy Latent Gain
            ((int)TBD.Profiles.ticESG);     // Equipment Sensible Gain
            ((int)TBD.Profiles.ticELG);     // Equipment Latent Gain
            ((int)TBD.Profiles.ticCOG);     // Polutant Generation

## Enums for Thermostat - Profiles

            ((int)TBD.Profiles.ticUL);       // Temperature Upper Limit
            ((int)TBD.Profiles.ticLL);       // Temperature Lower Limit
            ((int)TBD.Profiles.ticHUL);      // Humidity Upper Limit
            ((int)TBD.Profiles.ticHLL);      // Humidity Lower Limit

## Enums for TSD Building Results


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

## Enums for TSD Zone Results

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

## Enums for TSD Surface Results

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