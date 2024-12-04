**IMAU-FDM output is stored in three files for all locations separately.**

**The 3 files include:**
- 1D >> 10 day output of: surface elevation change (zs), firn air content (FirnAir), runoff (Runoff), total liquid water content (TotLwc), ice mass (icemass), fresh snow density (Rho0), refreezing (refreeze), rainfall input (rain), melt input (melt), snowfall input (snowfall), and vertical velocity at the firn top surface (vtot) including changes due to snowfall (vsnow), densification (vvfc), melt (vmelt), snowdrift erosion (vsnd), sublimation (vsub) and bouyancy (vbuoy). 

- 2D >> 30-day output of: density, temperature, age, liquid water content (lwc), depth and density change for each model layer. (up to 3000 layers between 3 to 15 cm)

- 2Ddetail >> 10-day output of: density ,temperature, liquid water content (lwc) and refreezing. (generally of the upper 20 m at an interval of 4 cm) 

-------

Often gridded output (so maps) is needed, for which these scripts can be used and adjusted accordingly:  

**>> ANT27_make_1D_ERA5_FDMv12A.py**
This script makes gridded output (3D: lon,lat,time) of 1D  files (time) from IMAU-FDMv12A 
Can be used for all variables from the 1D output files 
Notes: 
- Only FirnAir and zs should be detrended over the spin up period 
- If using with RACMO2.3p2-CESM >> Remove leap years in L56 and L60 by removing .25
- check attributes at the end of the script

**>> ANT27_make_2D_ERA5_FDMv12A.py**
This script makes gridded output (3D: lon,lat,time) of 2D files (time,depth) from IMAU-FDM output
Can be used for example for z550 and z830
Notes:
- it gives the depth of the deepest layer with density = 550/830 kg/m3: so it does not account for ice layers or moving averages

**>> ANT27_make_2Ddetail_ERA5_FDMv12A.py**
This script makes gridded output (3D: lon,lat,time) of 2Ddetail files (time,depth) from IMAU-FDM output
This can be used for example for surface snow density (upper 50 cm) or 10-m temperature. 
Notes:
- each layer is 4cm, given for the upper 20 m of the firn pack

