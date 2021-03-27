# March 31th 2021
## Items
- [ ] 1. restart test with ERS did not go successfully (though looks like it did restart)
- [ ] 2. how to set new history frequency. 
 
***

# March 24th 2021
## Items
- [x] 1. New mapping between lnd (1-degree) and ROF. 1) `fv0.9x1.25 (lnd), MERIT_Hydro (rof)`, 2)`fv0.9x1.25 (lnd), HDMA (rof)`. `/glade/work/mizukami/py_mapping/mapping_conversion/data/`
- [x] 2. How to activate restart writing?
- [x] 3. Variables sent back to CLM from mizuRoute. `rtmCTL%volr`, `rtmCTL%discharge`, and `rtmCTL%flood`.  How are these used in CLM?

## Discussions:

### 1. New mapping
Wait for Erik to correct names.

### 2. For restart test
Use ERS instead of SMS when making test case: e.g.,
 
`./create_test ERS_Vnuopc_Lm5.f19_g17_rMERIT.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-default -r . --no-build --queue premium --walltime 01:00:00`

Need to implement rpointer.rof reading statement in code and assign restart file name in mizuRoute.

### 3. ROF to CLM variables

Don't worry about now. They are not used in CLM.