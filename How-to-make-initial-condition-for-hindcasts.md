
Yi-Chi's version:
work direction: /data1/home/ychwang/DATA_process/GASS_ERA5IC/05-GOAMZN/01-IOP2/   

* step 1:
geticdata_loop_goamzn.csh

* step 2:
plevint_eraitm_intp_loopdate.ncl  
reference file: Use the original CAM5 SST file to gain locations of grid points.
-1 degree x 1 degree: cami-mam3_0000-01-01_0.9x1.25_L30_c100618.nc  
-25 km x 25 km : cami-mam3_0000-01-01_0.47x0.63_L30_c100929.nc   
  
* step 3:
replacedata_loopdate.csh  

Cheng-Shiang's version: