
# ARC 4

## course_examples

| experiment mcf | works out the box | type of error | Fix | works now
| -------------- |  --- | --  | --- | --- | 
| bomex_casim.mcf | N | Allocation would exceed memory limit | inc to 4G | Y
| casim_testing-Cu-4-0.mcf | N | In the configuration you must provide a group for component kid_testcase which has a timestep callback |
| fire_sc_casim_aerosol.mcf | N | Allocation would exceed memory limit **NEW** An error occurred in MPI_Waitall | inc 24 cores 8G mem and  ulimit -c unlimited
| fire_sc_casim.mcf | N | Segmentation fault  | inc to 4G 8 cores | Y
| fire_sc.mcf | Y | | | Y

## ideal_squall  

* does not work out the box `Can not find IO configuration key 'diagnostic_file' in the options database`

## shallow_convection

| experiment mcf | works out the box | type of error | Fix | works now
| -------------- | ---   |  --- | --- | --- |
| bomex_casim.mcf | Y |  | | Y
| bomex_casim_socrates  | N  | READ_SPECTRUM | add spectrum file | Y
| bomex | Y | | | Y
| parcon | N |`[ERROR] Can not find IO configuration key 'diagnostic_file' in the options database`


## stratus      
 
READ_SPECTRUM error fixed

| experiment mcf | works out the box | type of error |  Fix | works now
| -------------- | ---   |  --- | --- | --- |
| mbl_sc | N |  [ERROR] Socrates error: | correct spectrum file | Y
| mbl_sc_casim  | N  |  [ERROR] Socrates error: | correct spectrum file |  Y
| mbl_sc_diurnal | N  |  [ERROR] Socrates error: | correct spectrum file | Y


## transition

READ_SPECTRUM errors

## drybl    

error : `    Fortran runtime error: Attempting to allocate already allocated variable 'halo_swap_neighbours'`

## kidtestcase 

| experiment mcf | works out the box | type of error |
| -------------- |  --- | --  |
|casim_testing-Cu-4-0 | N |  ` In the configuration you must provide a group for component kid_testcase which has a timestep callback` |
|kidtestcase  | N | ` In the configuration you must provide a group for component kid_testcase which has a timestep callback`
| kidtestcase-Cu | N | ` In the configuration you must provide a group for component kid_testcase which has a timestep callback`
|kidtestcase-hills | N | ` In the configuration you must provide a group for component kid_testcase which has a timestep callback`
| kidtestcase-Sc| N | ` In the configuration you must provide a group for component kid_testcase which has a timestep callback`
| kidtestcase-squall| N | ` In the configuration you must provide a group for component kid_testcase which has a timestep callback`

## radiative_convective_equilibrium 

| experiment mcf | works out the box | type of error |
| -------------- |  --- | --  |
| RCE_casim | Y |  | 
| RCE_casim_noice | N | `[ERROR] Can not find integer entry with key '1'`
| RCE_casim_socrates | N | `READ_SPECTRUM`
| RCE_nocasim | Y |


## stable   
  
| experiment mcf | works out the box | type of error |
| -------------- |  --- | --  |
| lanfex_IOP1_casim| Y |  | 
| Fog_Porson2011 | N | READ SPECTRUM

## tank_experiments
  
| experiment mcf | works out the box | type of error |
| -------------- |  --- | --  |
| bubble_simple | N | `Fortran runtime error: Attempting to allocate already allocated variable 'halo_swap_neighbours'` |
| cold_bubble | N | `halocommunication.F90`
| straka | Y | 
| up_down_bubble| N |`halocommunication.F90`
| warm_bubble| N | `halocommunication.F90`


***
