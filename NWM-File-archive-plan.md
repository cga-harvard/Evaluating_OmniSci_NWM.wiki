## Data capture plan for 6-hour model time and prediction time intervals

### Datasets
1. For channel datafilee
2. For reservoir datafiles
3. For terrain datafiles

### For model runs at ~0h model time
Capture predictions for 
* present time (tm-00) @ 0h50, 
* each 6 hours in prediction time from 6 to 18 (short-range rt.f006, rt.f012, rt.f018) @ filetime 1h55 
* each 6 hours in prediction time 24-240 (rt.f024, rt.f030, …, rt.f234, rt.f240) @ filetime 6h05
* each 6 hours in prediction time 246-696 (rt.f246, rt.f252, …, rt.f714, rt.f720) @ filetime 18h00 (mem1) or 12h (mem2-4)

### For model runs at ~6h model time
Capture predictions for 
* present time (tm-00) @ 6h50, 
* each 6 hours in prediction time from 6 to 18 (short-range rt.f006, rt.f012, rt.f018) @ filetime 7h44 
* each 6 hours in prediction time 24-240 (rt.f024, rt.f030,…, rt.f234, rt.f240) @ filetime 12h07
* each 6 hours in prediction time 246-720 (rt.f246, rt.f252, …, rt.f714, rt.f720) @ filetime 01h00 +24h (mem1) or 15h30 (mem2-4)

### For model runs at ~12h model time
Capture predictions for 
* present time (tm-00) @ 12h50, 
* each 6 hours in prediction time from 6 to 18 (short-range rt.f006, rt.f012, rt.f018) @ filetime 13h44 
* each 6 hours in prediction time 24-240 (rt.f024, rt.f030,…, rt.f234, rt.f240) @ filetime 18h07
* each 6 hours in prediction time 246-720 (rt.f246, rt.f252, …, rt.f714, rt.f720) @ filetime 06h00 +24h (mem1) or 21h40 (mem2-4)

### For model runs at ~18h model time
* Capture predictions for 
* present time (tm-00) @ 6h50, 
* each 6 hours in prediction time from 6 to 18 (short-range rt.f006, rt.f012, rt.f018) @ filetime 19h44 
* each 6 hours in prediction time 24-240 (rt.f024, rt.f030,…, rt.f234, rt.f240) @ filetime 0h07
* each 6 hours in prediction time 246-720 (rt.f246, rt.f252, …, rt.f714, rt.f720) @ filetime 13h00 +24h (mem1) or 03h40 +24h (mem2-4)