In TAS object numbering starts from:

- Zone Surfaces, Construction Internal Conditions, TBD Zones, start from 0 
- Materials, Constructions, T3D Zones, TSD Zones, start from 1 

## Enums for TBD Surface Types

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