Contained in this Wiki are the methods and information pertaining to the data file `Plot1_soil_working_raw`

**Methods of Collection**

Soil samples were collected at GPS-marked locations throughout the field, each corresponding to a specific 1m^2 sampling plot.
* Samples were collected to a depth of 30cm using a post-hole digging shovel.
* Sample volume ~ 6.03 liters.

Post Collection
* Samples were dried for three or more days at 60 degrees C at the Range Cattle Research and Education Center (RCREC).
* They were then ground down to 2mm size using a mortar and pestle or soil grinder.
* Finished samples were taken to the Everglades Research and Education Center (EREC) for analysis.

Analysis
- pH: Calculated using a standard pH meter and electrode.
- Active Carbon (`ActiveC`): Calculated using the permanganate oxidizable carbon method with a spectrophotometer. 
    * Permanganate oxidizable carbon (`POXC`)(mg/kg) =  [0.02 mol/ L – (a + b × Abs)] × (9000 mg C/mol) × (0.02 L solution/Wt). Where,  
        * 0.02 mol/L = initial solution concentration  
        * a = intercept of the standard curve  
        * b = slope of the standard curve  
        * Abs = absorbance of unknown  
        * 9000 = milligrams of C oxidized by 1 mole of MnO4 changing from Mn7+ to Mn2+  
        * 0.02 L = volume of stock solution reacted  Wt = weight of air-dried soil sample in kg 
* Total Carbon (`TC`): Calculated by method of dry combustion using an Elantech FlashSmart NC soil analyzer.
* Mehlich-3-Phosphorus (`M3P`): Calculated using 20ml of Mehlich-3 extractant, then analyzed though Inductively Coupled Plasma Spectroscopy (`ICP`) using EPA method 200.7.
    * Calculation: Initial P conc mg/L x ((Extract Vol 20ml)/1000)/soil sample wt g)) x 1000 = mg/kg P dry soil
* Total Phosphorus (`TP`): Calculated through an extraction with 6 M HCL and analyzed through (`ICP`).
* Organic Matter (`OM`): The soil organic matter (`SOM`) was calculated by loss of ignition (`LOI`) using a muffle furnace. 
* Water Holding Capacity (`WHC`): Calculated by the difference between the volume of water added and the volume of water drained, minus the water held in the filter paper (1.98 ± 0.18 Sd ml), plus the water previously in the soil.
    * WHC = ((50ml — water drained — I .98 + water in soil previously)/50g) x 100         

**Details** 

`Plot1_soil_working_raw`: Combined raw data from analyzed soil samples at site FG-3.
- `Section`: Number that corresponds to a specific section of the field, labeled 1-12.
- `Variety`: Name of each crop variety that was tested. 10 varieties total. 
	- 1: Sunn Hemp (`SH`)
	- 2: Sorghum-Sudangrass (`SS`)
	- 3: `Yuma`
	- 4: `Puma`
	- 5: `Yuma-S`
	- 6: `Dongma`
	- 7: `Zhongma`
	- 8: `Han-FNQ`
	- 9: `Han-NE`
        - 10: `Han-NW`
- `Fertilizer_treatment`: Fertilizer treatment applied to variety. 
	- `None` = no fertilizer.
	- `Minimum` = 50 lbs N per acre + 50 lbs K2O per acre.
	- `High` = 150 lbs N per acre + 50 lbs K2O per acre.
- `Rep`: 1m^2 section of the treatment that was sampled from.
	- `NA`: No distinction in harvest zones before emergence.
        - `1`: Rep one. The below average performing rep.
        - `2`: Rep two. The above average performing rep. 
- `Sample_type`: The type of sample collected
        - `Preplant`: Soil sample taken before planting.
        - `Postharvest`: Soil sample taken after harvesting.
        - `Fallow`: Soil sample taken during the off-season. 
- `Date_sampled`: The date each sample was taken.
- `Date_analyzed`: The date when each sample was analyzed by the soil team at the Everglades Research and Education Center (`EREC`).
- `pH`: The pH level of the soil sample. 
- `Active_carbon_mgkg`: The amount of active carbon (`ActiveC`) present in the soil sample, in mg/kg.
- `Total_carbon_perc`: The total carbon (`TC`) percentage present in the soil sample. 
- `Mehlich-3_phosphorus_mgkg`: The amount of phosphorus (`P`) obtained through mehlich-3-P extraction (`M3P`) of the soil sample, in mg/kg.
- `Total_phosphorus_mgkg`: The total amount of phosphorus (`TP`) obtained through a digestion procedure of the soil sample, in mg/kg.
- `Ogranic_matter_perc`: The percentage of organic matter (`OM`) present in the soil sample. 
- `Water_holding_capacity_perc`: The water holding capacity (`WHC`) of the soil sample, as a percentage. 
 
