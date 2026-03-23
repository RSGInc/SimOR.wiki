# User-Defined Network Attributes

## Links

1. FWY_CAP_1HR - 1-hour freeway capacity - Used to store per hour freeway capacity
1. APP_CAP_1HR - 1-hour approach link capacity - Used to store per hour capacity on approach links
1. MB_CAP_1HR - 1-hour midblock capacity - Used to store per hour midblock (non-freeway) capacity
1. [Period]_METER - Period ramp meter link capacity - Used to store per hour ramp meter capacity by period
1. HOURLY_ROADWAY_CAP - 1-hour roadway capacity - Used to store per hour roadway capacity, later multiplied by the number of hours in a period
1. ADDVAL3 - User value 3 - Used as midblock capacity per period in the custom VDF function (Metro)
1. [Period]_TTC - Congested travel time by period - Used for auto skimming and transit run times
1. [Period]_[Mode]_TOLL - Toll by period and mode - Used for generalized cost calculation, gen cost = auto impedance for skimming

## Nodes

1. Boarding Penalty - Boarding penalty for transit based on the highest order transit available at the stop at that node - Used in transit skimming

## Zones

1. INTRDIST - Intrazonal distance for motorized modes - Used to set the distance skim diagonal
1. INTRDIST_WLK - Intrazonal distance for walking - Used to set the distance skim diagonal
1. INTRTIME - Intrazonal time for motorized modes - Used to set the motorized time skims diagonals

## Connectors

1. TSYS_HOLDING - Saves values from TSysSet - Used for KnR skimming, which adjusts the TSysSet field to temporarily accommodate the KnR (i) mode

## Stop Areas

1. isbrt - Equals 1 if the stop serves BRT - Used for stop type determination
1. isbus - Equals 1 if the stop serves bus - Used for stop type determination
1. iscrr - Equals 1 if the stop serves commuter rail - Used for stop type determination
1. islrt - Equals 1 if the stop serves LRT - Used for stop type determination
1. isscr - Equals 1 if the stop serves Streetcar - Used for stop type determination
1. istc (USER INPUT) - Transit center flag - Used for stop type determination
1. istm (USER INPUT) - Transit mall flag - Used for stop type determination
1. op_bushr - Number of buses serving the stop in off peak hours - Used for stop type determination
1. sttyp - Stop type, defines the desireablity of a stop, "A,B,C" > "D" > "E" - Used to set the stc and wtpf
1. stcon - Stop type constant value depending on the stop type - Skimmed during transit skimming, with the "average stop type constant skim" being the sum of the stop type constants at the stops a path boarded a vehicle at, divided by number of boardings
1. wtpf - Wait Time Perception Factor applied to wait times depending on the stop type - Used in transit skimming

## 

