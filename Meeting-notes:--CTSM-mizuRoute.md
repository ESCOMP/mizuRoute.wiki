Link to [status of mizuRoute](https://github.com/ESCOMP/mizuRoute/wiki/Status-of-mizuRoute) 

Notes from (roughly) weekly meeting. 
From Oct 1st 2023 is bi-weekly, and paused from August and September 2025 due to the other high priority obligation for Erik

# December 9th, 2026

- Three PRs, stand-alone regression test, ctl-toml conversion tool and removing namelist. 
- Going over CESM and CTSM test cases. 

Priority is to 1) merge these three PRs and 2) complete hydroshed network/mesh, then 3) work on tracer PR (resolve conflict and merge), and work on issue #661 (this takes some thinking and testing outside fortran code on physics)  


# November 2nd, 2026

Meeting with Dave 

Agenda:
- Naoki, show budget with MOM, and other fully coupled results
- Results with new (new to us) global grid (HydroSHEDS) that allows ESMF mapping on the fly (https://www.hydrosheds.org/)
- Used Codex to convert HydroSHEDS shape file to mesh and network (fixed holes and mismatches)
- An issue is that we need to add some extra cells in catchment mesh for the mismatch of mizuRoute land/ocean grid with CTSM
- Need for moving mizuRoute grids to the new MOM t233 grid (Post-CESM3 release)
- Greenland and Antarctica river maps (have Greenland, and Antarctica from Sean)
- Naoki needs a Claude account (can CGD give him one? RAL needs a project code that pays for it)

# September, 29st, 2026

Went through John's PR (it is ready to be reviewed). Added a comment and a question. Erik will look later. 

To-do
- test current CTSM with mizuRoute main branch to make sure runoff mapping is ok
  - HDMA, HDMA-lake, 0.5 degree. with irrigation options.
- close #426
- tagging v3.2.0
- John's PR merge


# September, 16st, 2026

Merged unit conversion for direct transfer to outlet- #650, so that ready for new tag, v2.3.0

Closing Issue #526 - Make a note that pass-through test show no loss of water and budget is nearly closed, and close it. 

Closing discussion #573 (CESM coupled run - budget report). Summarize budget table description (so don't forget how to read the table)  

Plan to move project [planning for tags and PR's](https://github.com/orgs/ESCOMP/projects/14) to milestone that includes relevant issues and PR. Erik created v2.3.0 milestone. Need to attach issues and PRs


# September, 1st, 2026

After including glc_runoff and expanding r05mz grid to cover land model land grid, there is still "big" water balance error (~0.01 kg/m2/s) compared to MOSART (~0.0003 kg/m2/s), 30 times larger. 

## MOSART

Water balance residuals (kg m⁻² s⁻¹)

| Year | Date   | atm       | lnd      | rof       | ocn       | ice NH    | ice SH    | glc       | **SUM**   |
|-----:|-------:|----------:|---------:|----------:|----------:|----------:|----------:|----------:|----------:|
| 17   | 180101 | -0.029495 | 0.112282 | 0.132528  | 0.037383  | -0.149829 | -0.106033 | 0.000000  | -0.003163 |
| 18   | 190101 |  0.020012 | 0.142533 | 0.006955  | -0.239631 | 0.024573  | 0.085122  | -0.039836 | -0.000273 |
| 19   | 200101 | -0.006263 | 0.027514 | -0.007925 | 0.005282  | -0.024885 | 0.040086  | -0.034238 | -0.000429 |
| 20   | 210101 | -0.014985 | 0.096853 | 0.008160  | 0.226092  | -0.066158 | -0.213858 | -0.036632 | -0.000528 |
| 21   | 220101 | -0.003078 | 0.057330 | -0.005572 | -0.293930 | 0.096879  | 0.181698  | -0.033496 | -0.000170 |

## mizuRoute — glacier runoff, complete land coverage

Water balance residuals (kg m⁻² s⁻¹)

| Year | Date   | atm       | lnd      | rof       | ocn       | ice NH    | ice SH    | glc       | **SUM**   |
|-----:|-------:|----------:|---------:|----------:|----------:|----------:|----------:|----------:|----------:|
| 17   | 180101 | -0.033448 | 0.050184 | 0.057516  | 0.020019  | -0.046704 | -0.060201 | 0.000000  | -0.012636 |
| 18   | 190101 |  0.004729 | 0.022633 | -0.012659 | -0.163654 | 0.174187  | -0.001328 | -0.033455 | -0.009547 |
| 19   | 200101 |  0.005980 | 0.093683 | 0.000121  | 0.064115  | -0.096787 | -0.043540 | -0.033764 | -0.010193 |
| 20   | 210101 | -0.002837 | 0.141958 | 0.002747  | -0.190401 | 0.077784  | -0.008579 | -0.030388 | -0.009716 |
| 21   | 220101 | -0.017247 | 0.137223 | -0.005063 | -0.078780 | -0.000710 | -0.015889 | -0.029615 | -0.010080 |

## mizuRoute — no glacier runoff, incomplete land coverage

Water balance residuals (kg m⁻² s⁻¹)

| Year | Date   | atm       | lnd      | rof       | ocn       | ice NH    | ice SH    | glc       | **SUM**   |
|-----:|-------:|----------:|---------:|----------:|----------:|----------:|----------:|----------:|----------:|
| 17   | 180101 | -0.016713 | 0.139214 | 0.054429  | -0.097529 | -0.093662 | -0.044444 | 0.000000  | -0.058705 |
| 18   | 190101 | -0.017179 | 0.075292 | -0.008365 | -0.278303 | 0.114777  | 0.060889  | -0.041475 | -0.094364 |
| 19   | 200101 |  0.017069 | 0.077817 | -0.001507 | 0.026964  | -0.040112 | -0.130878 | -0.031081 | -0.081727 |
| 20   | 210101 | -0.010276 | 0.082606 | -0.001659 | -0.272107 | 0.058477  | 0.089186  | -0.032163 | -0.085936 |
| 21   | 220101 | -0.005857 | 0.084415 | -0.003407 | -0.187167 | 0.104620  | -0.043592 | -0.035251 | -0.086239 |

## Ice direct to outlet (`wfrzrof`)

Water balance residuals (kg m⁻² s⁻¹)

| Period | atm        | lnd         | rof         | ocn        | ice NH     | ice SH     | glc        | **SUM**     |
|:------|-----------:|------------:|------------:|-----------:|-----------:|-----------:|-----------:|-------------:|
| Jan   | 0.00000000 | -0.07691729 | -0.00000134 | 0.07616270 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00075593 |
| Feb   | 0.00000000 | -0.12284466 | -0.00000158 | 0.12200198 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00084425 |
| Mar   | 0.00000000 | -0.14692410 | -0.00000158 | 0.14572671 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00119897 |
| Apr   | 0.00000000 | -0.18318072 | -0.00000175 | 0.18268683 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00049564 |
| May   | 0.00000000 | -0.22902479 | -0.00000080 | 0.22786952 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00115607 |
| Jun   | 0.00000000 | -0.23596107 | 0.00000073  | 0.23410147 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00185887 |
| Jul   | 0.00000000 | -0.21421625 | -0.00000701 | 0.21347653 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00074673 |
| Aug   | 0.00000000 | -0.14017879 | -0.00000315 | 0.14012082 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00006112 |
| Sep   | 0.00000000 | -0.14063393 | 0.00000000  | 0.13914664 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00148729 |
| Oct   | 0.00000000 | -0.20948344 | -0.00000134 | 0.20878199 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00070279 |
| Nov   | 0.00000000 | -0.08836071 | -0.00000012 | 0.08793816 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00042267 |
| Dec   | 0.00000000 | -0.09356903 | -0.00000068 | 0.09275607 | 0.00000000 | 0.00000000 | 0.00000000 | -0.00081364 |
| **Annual** | **0.00000000** | **-0.15699123** | **-0.00000156** | **0.15611591** | **0.00000000** | **0.00000000** | **0.00000000** | **-0.00087689** |


Things to check: model area, mesh area, area used rof_to_ocn mapping. Direct_to_outlet routing check. 

maybe good to have unit-test for direct_to_outlet routines
relevant lines:
https://github.com/ESCOMP/mizuRoute/blob/72ebcf693906cc9b5e3332e334ebae6fde55619b/route/build/src/mpi_process.f90#L287
https://github.com/ESCOMP/mizuRoute/blob/72ebcf693906cc9b5e3332e334ebae6fde55619b/route/build/src/mpi_process.f90#L2912
https://github.com/ESCOMP/mizuRoute/blob/72ebcf693906cc9b5e3332e334ebae6fde55619b/route/build/cpl/RtmMod.F90#L504
https://github.com/ESCOMP/mizuRoute/blob/72ebcf693906cc9b5e3332e334ebae6fde55619b/route/build/src/mpi_utils.f90#L880




# August, 4th, 2026 Meeting with Dave L.

Action items
Look at budget (need to turn on). 
Try creating hru based rof-ocen mapping. 


## Agenda:
- Coupled simulation progress
   - Based on cesm3_0_alpha08a
   - Trying to match an older simulation, most important is comparing to MOSART
   - Plots to show
   - Got smoothing for ROF to OCN working
   - Fixed various problems for area
   - Matching defaults that MOSART uses: 
   - area correction in place
- Still need to handle:
   - Direct to ocean data for coasts/islands where land_frac > 0.0 but ROF is ocean
   - GLC to ROF direct
- Tracer work
   - Need to test with something
   - Are water isotopes possible to pass
- FYI: SUMMA will be coupling to mizuRoute

# July 21st 2026

We figured out that the smoothed mapping files had the wrong units for area. And Naoki found that we needed to divide by R^2 to convert units of area from the m^2 in the topo file to steradian on the mesh/mapping files, rather than just R.

# July 7th 2026

Working on getting a case to work. Naoki sent a case to isolate if the problem was from adding the mapping file between ROF and OCN. That case failed so indicated that it was a problem with that mapping.

# June 9th 2026

Talked about CESM (cesm2_0_beta10-1350-g3c5a71a) runs with mizuRoute.
 
Hybrid run using restart file for mizuRoute created by other run failed after the 1st time step if using ROF-OCEN nearest neighbor mapping file, but the error message is unclear. Indicating CLUBB failed, but we suspect the ocean model failed. It runs without ROF-OCEN mapping input for 3yrs without error. Confirm  CESM (cesm2_0_beta10-1350-g3c5a71a) runs with MOSART for hybrid run for 5 years.

Use `$CESMROOT/cime/tools/mapping/map_field` to check the remapped discharge field with the ROF-OCEN mapping file (tool under cime6.1.146), Remapped discharge at the ocean filed looks ok, but not sure if the magnitude of remapped field are ok, and need to compare to MOSART case. I used this tool to remap the 1st time step discharge from failed cesm mizuRoute run (there is history output netcdf including the 1st time step result).


# May 12th 2026

Erik and Naoki

## Runoff map:
Naoki ran the runoff_map tool for the mizuRoute r05 grid and it worked! So we just need to try it out in a CESM simulation

## Simulation:
Naoki will run a simulation as the code is now with the new ROF to OCN smoothed mapping file.

## Coupled to Ocean Issues
We went through the top level caps to figure out how runoff is handled. A problem we have with mizuRoute for coupled to ocean is gridcells that CTSM think are land -- but mizuRoute thinks are ocean. MOSART handles this by handling runoff over the ocean points. We went through the code and a design that would handle the ocean points -- only in the cap. So this wouldn't touch the main mizuRoute code. The half degree grid from MOSART would go over ocean cells (so coastal points need to fit with the mizuRoute mesh there).

### Things to do:
* Code changes in cap
* Recreate mesh with r05 ocean points added to the end
* Recreate mapping files
* Recreate runoff map file from ROF to ocean
* Leave ntopo file alone

## Tracers:
Working on this. Looking better. Had tracers moving faster than water. Included advection within the river reach based on discharge.



We also decided to move our meeting with Dave to next month on the 24th.

# Apr 14th 2026

* PR #617 (small fix) and #598 (multiple tracer).  

  Erik and me reviewed PR #617 together and ready to merge

* tag v3.1.1 after #617.  #598 (tracers) is large PR.

  I will tag after PR#617 merged

* talked about hybrid restart issue #621.  We decided what to do (change buidnml)

* Compiling on izumi:  it is compiled with gnu, but very slow for some reason.  Try compiling nag. 

The next step: 

* Run longer CESM with the latest mizuRoute (issue #621)
* CESM mizuRoute data (mesh and ocean-river mapping generation)
* test multiple tracers


# Feb 27st 2026 meeting

Talked about how to run longer cesm3.

Reference case:

Go to https://github.com/NCAR/cesm_dev

Each run is stored in issue. Use the latest B1850C_LTso  

e.g., 

/glade/campaign/cesm/cesmdata/cseg/runs/cesm2_0/b.e30_alpha08b.B1850C_LTso.ne30_t232_wgx3.299/timing

11yr for 24hrs 27 nodes

Make sure to turn off DEBUG (to FALSE)

I created scripts to create cases and setup. /glade/u/home/mizukami/proj/cesm-mizuRoute

- 1_create_new_case.sh  
- 2_case_setup.sh

We want to replicate the CESM_dev case (283): b.e30_alpha08a.B1850C_LTso.ne30_t232_wgx3.283, which is here: 

/glade/campaign/cesm/cesmdata/cseg/runs/cesm2_0/b.e30_alpha08a.B1850C_LTso.ne30_t232_wgx3.283

There's a source mod and some user_nl_* files to copy from

#### CESM wide move to ifx compiler:

We've found problems with if statement short-circuiting and NaN's, especially NaN's in fill values.

There's a CTSM PR with the updates to submodules needed here:
  https://github.com/ESCOMP/CTSM/pull/3786

# January 21st 2026 meeting with Dave

- https://docs.google.com/presentation/d/1fCx4Q0NWM0StSbEd7QZTmznQLbXUr4wM
- 5 month results with B cases
- What do we do next, who do we involve in Ocean?
- Adding tracers is something Naoki is working on

**Things to do:**

- [x] Create a new branch of CTSM mizuRoute_ctsm5.4.003 (Erik will do) (add_mizuRoute_4_cesm)

- [x] Update cesm branch version to cesm3_0_alpha08a, pointing to above ctsm branch (add_mizuRoute_4_cesm)

- [ ] Replicate a CESM case. Erik suggests: https://github.com/NCAR/cesm_dev/issues/252
  Case on Derecho under: /glade/campaign/cesm/cesmdata/cseg/runs/cesm2_0/b.e30_alpha08a.B1850C_LTso.ne30_t232_wgx3.283
  compset: B1850C_LTso resolution: ne30pg3_t232_wg37 has user_nl_* file changes and SourceMods
  use it's PE layout
  Run at least 5 years

- [ ] Figure out why mizuRoute pass discharge from small islands (where CTSM does not have lands) to the ocean. Check if mizuRoute generate discharge somehow.

- [ ] Activate area correction for mizuRoute. This is expected to have small impact on discharge, but for fully-coupled run (chaotic system), impacts on atm/ocean may be greater than expected.

- [ ] Check how MOSART handle snowcap (tracer or directly sent to the ocean)

- [ ] Make sure to pass snowcapped runoff to mizuRoute and handled in the same as MOSART. 

- [x] Check PE layouts and make some changes so that the simulation runs for a few years.

- [ ] Scatter plots of discharge at outlet of some of river basins between MOSART vs mizuRoute, to check there is no systematic bias between MOSART vs mizuRoute

- [ ] turn on CISM.

- [ ] Meet with Bill Sacks and Sean Swenson about the snowcapping aspects

- [ ] Meet with Dave and Mike, when we think we have something solid, check with steps to do


# December 17th 2025 meeting

Tracer module (maybe along with RCHFLX data structure ) refactoring. hoping to get some suggestion. 

CESM with mizuRoute (MOSART 0.5degree) now runs (after fixed units of discharge exported to coupler). 

A few puzzling things: 
got wall-clock limit error it does look the run completed.  -> rerunning with longer wall-clock (30min->40min)
rof import/export variables in coupler history file is 1D (not 2D).

The next thing is
Run mosart case and mizuRoute case for longer period (5 months) given a 12hr wall-clock 



# November 19th 2025 meeting
Looked at error in previous run for `ne30pg3_t232.HISTC_CAM70%LT_CLM60%BGC-CROP_CICE_MOM6_MIZUROUTE_DGLC%NOEVOLVE_WW3` (mizuRoute case)

Looks like one day run, but ROF frequency was one day and cpler history output is also one day, it is difficult to see what is going on.

To further test, 
For `ne30pg3_t232.HISTC_CAM70%LT_CLM60%BGC-CROP_CICE_MOM6_MIZUROUTE_DGLC%NOEVOLVE_WW3`, Set higher ROF frequency (1day -> 3hr) and output cpler history file to 1 hour

For `ne30pg3_t232.BHISTC_LTso` (mosart case). Set ROF frequency to 1day and output cpler history file to 1 hour

Submitted two jobs. 



# October 15th 2025 meeting with Dave

- Things for Naoki to work on
- There is a proposal for mizuRoute Ifhan, next FY 2027
- Work on coupling to ocean for the water isotope work
   - See this Discussion: https://github.com/ESCOMP/mizuRoute/discussions/574
   - Start with the MOSART grid for mizuRoute
   - Replicate what MOSART does in mizuRoute: f09_t232.I2000Clm60SpMizGs.derecho_intel vs f09_t232.I2000Clm60Sp.derecho_intel
   - A difference is mizuRoute doesn't have HRU's over ocean. We think this might be OK, because MOSART probably only sends to ocean over land.
   - Test B compset to run with longname: 2000_DATM%CLMGSWP3v1_CLM60%SP_CICE_MOM6_MIZUROUTE_DGLC%NOEVOLVE_SWAV (stub wave model)
   - 2000_DATM%CLMGSWP3v1_CLM60%SP_CICE_MOM6_MOSART_DGLC%NOEVOLVE_SWAV
   - This will need work on setting up a PE layout
``` xml
	<ntasks>
	  <ntasks_atm>448</ntasks_atm>
	  <ntasks_lnd>208</ntasks_lnd>
	  <ntasks_rof>16</ntasks_rof>
	  <ntasks_ice>224</ntasks_ice>
	  <ntasks_ocn>64</ntasks_ocn>
	  <ntasks_glc>16</ntasks_glc>
	  <ntasks_wav>16</ntasks_wav>
	  <ntasks_cpl>448</ntasks_cpl>
	</ntasks>
	<nthrds>
	  <nthrds_atm>1</nthrds_atm>
	  <nthrds_lnd>1</nthrds_lnd>
	  <nthrds_rof>1</nthrds_rof>
	  <nthrds_ice>1</nthrds_ice>
	  <nthrds_ocn>1</nthrds_ocn>
	  <nthrds_glc>1</nthrds_glc>
	  <nthrds_wav>1</nthrds_wav>
	  <nthrds_cpl>1</nthrds_cpl>
	</nthrds>
	<rootpe>
	  <rootpe_atm>0</rootpe_atm>
	  <rootpe_lnd>16</rootpe_lnd>
	  <rootpe_rof>0</rootpe_rof>
	  <rootpe_ice>224</rootpe_ice>
	  <rootpe_ocn>448</rootpe_ocn>
	  <rootpe_glc>0</rootpe_glc>
	  <rootpe_wav>0</rootpe_wav>
	  <rootpe_cpl>0</rootpe_cpl>
	</rootpe>
```
- What else needs to be done for water isotopes?
- mizuRoute will need the capability of having multiple tracers (of any number) to support this work
- Add some estimates and dates to some of this -- request from Dave, also send to water isotope project
- Water isotopes 5 year project, 1.5 to be able to run, Naoki 0.5 FTE for 1 year
- cesm3.0 release: Naoki do scientific simulation, documentation is already there

# October 7th, 2025
 - how to output mediator output. The purpose is to perform ROF water balance check between mediator and ROF, i.e., total runoff from mediator match with discharge to oceans and endorheic (terminal) lakes and water volume in river reaches and lakes. 

Add to user_nl_cpl:
``` fortran
     histaux_rof2med_file1_auxname = rof.24h.avrg
     histaux_rof2med_file1_doavg = .true.
     histaux_rof2med_file1_enabled = .true.
     histaux_rof2med_file1_flds = all
     histaux_rof2med_file1_history_n = 24
     histaux_rof2med_file1_history_option = nhours
     histaux_rof2med_file1_ntperfile = 2
     history_n_rof_avg = 1
     history_n_rof_inst = -999
     history_option_rof_avg = ndays
     history_option_rof_inst = never
     histaux_lnd2med_file1_auxname = lnd.ncpl.inst
     histaux_lnd2med_file1_doavg = .true.
     histaux_lnd2med_file1_enabled = .enabled.
     histaux_lnd2med_file1_flds = all
     histaux_lnd2med_file1_history_n = 1
     histaux_lnd2med_file1_history_option = ndays
     histaux_lnd2med_file1_ntperfile = 1
```

And you'll probably want to edit the list for histaux_lnd2med_file1_flds

 - Outstanding issues - Shervan's build question. Went through the issue and came up with a definition of done for it.

 - Next plan for CESM-mizuRoute (Naoki will make up some time I did not work for this)

 - synergy between this and iCESM project - river multi-tracer capability


# July 23rd, 2025
 - Need to discuss plans until end of September

# July 2nd, 2025
 - Set a date to talk with lawyer
 - Planning for change of branches (cesm-coupling copied to main), and version names and tags v3.0.0 will be the license change (will lock cesm-coupling after this)
 - Set branch rules, locked the serial branch

# June 18th, 2025
 - Talked about mizuRoute documentation
 - Talked about the license as well

# May 23th, 2025
 - Looks like I have updated my local ctsm to ctsm5.3.031 version, but I have not got chance to test this with the latest mizuRoute yet.
 - ENS PR (#539) has been merged
 - Started the PR for license change

# May 7th, 2025
 - Went over the DART PR and added some comments to it
 - Went over the ENS PR and worked on another check to make sure it's complete
 - Talked about nvhpc compiler, Naoki having a problem with an OpenMP case. Will try without it.
 - Naoki updated his local version to the ctsm5.3.031 version on the CTSM branch and will play with this. 
 - documentation (separate github repo? like ctsm - https://github.com/ESCOMP/ctsm-docs/tree/gh-pages)
   READTHEDOCS has some nice functionality for building that looks useful. The github.io workflow seems to be more custom built. But, after the CTSM documentation is updated we should talk to Sam Rabin about this and decide how it should be done in mizuRoute. But, no reason to abandon readthedocs right now.

# April 23, 2025
 - Talked about license issue a bit
 - Talked about the DART issue and ask Kevin to make a PR (and he did while we were talking!)
 - Went over the constituent PR again, and talked about a few last changes to make

# April 16, 2025
 - Naoki's merge conflicts in his tracer PR
 - We merge Jim's st_archive PR in
 - Authorized Erik to make a tag after he runs testing, as needed for CESM/CTSM
 - Tagging process is to make a tag on the local, push to ESCOMP, edit the release notes, using the autogenerate release notes process
 - Erik will reach out to Brian/Mike about License process

# Mar 26, 2025 
 - Shervan's PR 
 - Status on Erik's PR (MERIT with gnu has problem in ESMF part now)
 - mizuRoute input data (need to update on HDMA-lake data again)
 - VS code (fortran syntax highlight)
    See https://github.com/ESCOMP/CTSM/discussions/2139

# Mar 14, 2025 (with Dave)

- Short meeting
- Naoki already presented on his concentration flow work, so won't repeat that here
- Things Naoki is working on:
1. Finish concentration flow (restarting need to be implemented)
1. Coupling with MOM (have Greenland network from Sean, need to add it to our standard grids, need Antarctica)
1. More with lakes? (we've been stuck waiting for Erik to get time to work on the coupler plumbing for this)
- I2000Clm60SpMiz with f09_f09_rHDMAlk_mg17 will be the scientifically supported simulation? How many years will I2000Clm60Sp be run for?
(mizuRoute can be compared to MOSART for the base case, and papers could be written about impact of things like lake on and off, and irrigation and the like...)
- Erik: Updating mizuRoute to latest, so that Naoki can run a preview of the scientifically supported resolution with latest CTSM
- Regional setup! Add documentation about the process for the release.
- FYI: We need to change the license from GPL to Apache 2.0. Will mean contacting all 8 of the contributors (only 4 are outside)
- FYI: For the release we'll use the POP high resolution mask mt13, but after ctsm6.0 we should update to use one of the MOM high resolution masks that's being developed


# Feb 10th, 2025

- Went through a few outstanding PRs - one is discharge direct insertion code (not much to do with ctsm-coupling), and constituent transport draft. Erik will take a quick look at both PRs. Direct-insertion codes are more ready to be merged (to just clean PR list). 


# Nov 20th, 2024
Meet with Dave, Erik, Naoki

- funding for Naoki (TSS funding used for mizuRoute correct?)
- Tracer funding won't come because of a financial policy disagreement between university and NCAR (they wanted to do a contract which NCAR couldn't do)
- Talk about ROF CUPiD notebooks

# Nov 15th, 2024

- merged two open PRs ([removing mpir_barrier #494](https://github.com/ESCOMP/mizuRoute/pull/494), [clean up #491](https://github.com/ESCOMP/mizuRoute/pull/491))

- also [floodplain #470](https://github.com/ESCOMP/mizuRoute/pull/470) is merged


# Oct 30th, 2024

Merged three open PRs (git_freximod, removing manage_externals, and rpointer file name change)


# Oct 1st, 2024

Went over new issue for rpointer file and PR's as well as planning for next CESM tag.
Changed project board to include next planned tag:

https://github.com/orgs/ESCOMP/projects/14/views/1?layout=board

# Sep 18th, 2024

**Default Branch changes:**

Goal is to make cesm-coupling default.

1. Branch name change: develop -> develop_serial (not done yet)
1. Default branch change: make cesm-coupling default (done)
1. Branch name change: main -> main_serial (not done)
1. Branch name change: cesm-coupling -> main (not done)

What are the consequences of doing this -> seems to be no side-effect by just changing default

[PR #482](https://github.com/ESCOMP/mizuRoute/pull/482): generic variable names in history files


# Sep 4th, 2024

Erik started working on mizuRoute and found hybrid run failed on nldas merit cases (BLAS memory allocation error), potentially error is from regional CTSM run (CTSM uses BLAS, but mizuRoute does not). Need to test running CTSM over NLDAS domain without mizuRoute to confirm this.

Erik will look into issue# 417 (testing on derecho), 452 (ESMF) and 465 (test list).

Naoki will look into issue# 455 (continue run for standalone), 481 (variable name improvement) and #396 (floodplain)

# Aug 21st, 2024

Dave's comments: For hydrology standpoint, daily analysis is useful. Daily analysis would be useful for hillslope hydrology. Create a set of river flow metrics, particularly, metrics to characterize river flow difference between Hillslope hydrology option on and off. Also metrics to characterize flushiness of flow. CLM tends to be flushy river flow (at daily scale) due to low baseflow ratio to total runoff. 


1. Reservoir model implementation (including [Inne's](https://gmd.copernicus.org/articles/15/4163/2022/) and [Shervan's](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2022WR032400) work)
   
    New HDMA-Hydrolake network data including parameters used for Hanasaki reservoir model (H06)
/glade/campaign/cgd/tss/people/mizukami/mizuRoute_data/cesm_mizuRoute/ancillary_data/Network_topology_HDMA_HydroLake_v4_cdf5.nc <br />

1. Tested simulation including lake with H06 model.

    see [diagnosis notebook](https://github.com/nmizukami/rof_postprocess-analysis/tree/for_cupid/notebook) or /glade/u/home/mizukami/proj/ctsm-mizuRoute/postprocess+analysis/ 

1. ROF diagnostic notebook in CUPiD

    Use the same NBs in item 2. <br />
    Add NB1 (month, annual, and seasonality), NB2 (ocean discharge), NB3 (daily analysis).<br />
    A few changes may be needed before adding these NBs in CUPiD are 1) change toml to yaml and 2) shapefile read using geopandas not fiona package.<br />

1. Frozen land (Antarctica and Greenland) river network

    Sean occasionally working on this. 
    Antarctica network looks good. can run with cesm coupling framework  
![Antarctica_streamorder](https://github.com/user-attachments/assets/e9428373-1ba6-402b-b149-23e9a24add4b)

1. Floodplain implementation

    The channel geometry similar to the one in [Yamazaki et al. 2011](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2010WR009726) (but different routing method) <br />
    https://github.com/ESCOMP/mizuRoute/pull/470 <br />
    Would like to take an another look at the simulations before merging. 

1. Tracer work

    Working with Michael Rawlins for a contractor setup so he can send me $50k FY25 (work needs to be done by end of March 2025) to implement tracer in mizuRoute and test this at his study basins. His focus is Alaska North Slope. <br />
    Routed runoff simulation example with mizuRoute (standalone) in one of the basins

1. Erik will start doing more work on mizuRoute for it to be part of CESM3.0 now that dust emissions are in.



# Aug 7th, 2024
Planning work till meeting with Dave (see milestone cesm3.0.0)

I can soon switch cesm-coupling to main.  maybe main to serial, and maybe check develop is the same as main. if so, remove develop.  Figure how to do.....

# July 24th, 2024

Going through issues that is still open. Some of them are not valid any longer. Some of the open issues to be looked at: #218, #212, #296, #301, #382, #452.

Erik and I went through these issues, and want to see if this can be closed or not. https://github.com/ESCOMP/mizuRoute/issues/382


# July 10th, 2024

Tried running ESMF_AWARE_THREADING on and then running, but hang in the beginning of the run. 
CMEPS has some bug for enabling hybrid parallel run (with ESMF_AWARE_THREADING on) for ROF. Added two issues so they are aware of this.


# May 8th, 2024
### Diagnostic metrics for ROF

I am willing to contribute for MOSART (and mizuRoute) diagnostics. I have some notebooks to building on 

### PE layout for CTSM-ROF coupling

First, to get PE layout, type `./pelayout` under case directory. To change PE layout, consider hybrid PE layout for ROF component (using MPI tasks and threads). Make sure that total processors = NTASKS * NTHRDS \
e.g., if we have 10 nodes, meaning that 1280 cores are available, these are acceptable
10 MPI tasks (NTASKS=10) and 128 threads (NTHRDS=128) \
40 MPI tasks (NTASKS=40) and 32 threads (NTHRDS=10) \
128 MPI tasks (NTASKS=128) and 10 threads (NTHRDS=10) \

You will have to turn on `ESMF_AWARE_THREADING`\
`./xmlchange ESMF_AWARE_THREADING=True`

Reminder to change PE layout.\
to change NTASKS for ROF, \
`./xmlchange ROF_NTASKS=10` \
to change NTHRDS for ROF,\
`./xmlchange ROF_NTHRDS=10` \


**sequential vs. concurrent**\
You can change `ROOTPE` (starting core ID) for each component. For example, to change ROOTPE for ROF,\
`./xmlchange ROOTPE=3968` \

In the PE layout below, ATM and ROF have their own task sets. ATM use 0-127 cores (128 tasks) and CPL/LND/ICE/OCN/GLC/WAV have 128-3967 cores (3840) and ROF use 3968-5247 cores (1280 tasks)
```
Comp  NTASKS  NTHRDS  ROOTPE PSTRIDE
CPL :   3840/     1;    128      1
ATM :    128/     1;      0      1
LND :   3840/     1;    128      1
ICE :   3840/     1;    128      1
OCN :   3840/     1;    128      1
ROF :   1280/     1;   3968      1
GLC :   3840/     1;    128      1
WAV :   3840/     1;    128      1
ESP :      1/     1;      0      1
```

To performance test, use `./create_test` under `cime/scripts` directory

e.g., \
./create_test PFS.f09_mg17,I2000Clm60Sp.derecho_intel.clm-default


# Apr 17th, 2024 (with Dave L.)

Updates:
* Naoki is working on a floodplain implementation currently. 
* Naoki may start working on tracers
* Naoki is also looking at future prediction of lakes as a project (especially endorheic lakes)
* After dust emissions, Erik should be able to get back to mizuRoute.
* First priority for Erik is to get mizuRoute working again/tested in CESM tags
* And also to have mizuRoute as part of CTSM checkouts
* Next priority for Erik is passing lake fields

Priorties evaluation:
1. floodplain
1. tracers
1. managed reservoirs?
1. Visualization of top 50 rivers and output to each ocean?
1. lakes in CTSM
1. Dataset creation for Paleo work?
1. Coupling to MOM See [Aug-2-2023](#aug-2nd-2023-with-sean-and-mike-levy)
1. Coupling to hillslope model in CTSM?


# Mar 27th, 2024

Q1: Do CESM use _end_ or _start_ of time step (e.g., currTime, startTime, stopTime etc.)? this is where they are defined 
in nuopc/rof_comp_nuopc.F90 

currTime: current time (for initialization phase, it is equal to startTime for start up run or restart time for restart run)
startTime: simulation start time (it is the same for start up run or restart run)
stopTime: simulation end time

```
 432     !----------------------
 433     ! Initialize time managers in mizuRoute
 434     !----------------------
 435 
 436     ! Get clock properties
 437     call ESMF_ClockGet( clock, &
 438          currTime=currTime, startTime=startTime, stopTime=stopTime, refTime=RefTime, &
 439          timeStep=timeStep, rc=rc)
 440     if (ChkErr(rc,__LINE__,u_FILE_u)) return
 441 
 442     ! Get coupling interval in day
 443     call ESMF_TimeIntervalGet( timeStep, d=coupling_period, rc=rc)
 444     if (ChkErr(rc,__LINE__,u_FILE_u)) return
 445 
 446     ! get ymd integer and string for start time, end time and reference time
 447     ! for continuous run, start time == current time
 448     call ESMF_TimeGet( currTime, yy=yy, mm=mm, dd=dd, s=curr_tod, rc=rc )
 449     if (ChkErr(rc,__LINE__,u_FILE_u)) return
 450     call shr_cal_ymd2date(yy,mm,dd,curr_ymd)
 451 
 452     call ESMF_TimeGet( startTime, yy=yy, mm=mm, dd=dd, s=start_tod, rc=rc )
 453     if (ChkErr(rc,__LINE__,u_FILE_u)) return
 454     call shr_cal_ymd2date(yy,mm,dd,start_ymd)
 455 
 456     ! Always have simulation start at current time
 457     call shr_timeStr( currTime, simStart )
 458 
 459     call ESMF_TimeGet( stopTime, yy=yy, mm=mm, dd=dd, s=stop_tod, rc=rc )
 460     if (ChkErr(rc,__LINE__,u_FILE_u)) return
 461     ! adjust stopTime for mizuRoute clock
 462     stopTime = stopTime - timeStep
 463     call shr_cal_ymd2date(yy,mm,dd,stop_ymd)
 464     call shr_timeStr( stopTime, simEnd )
 465 
 466     call ESMF_TimeGet( refTime, yy=yy, mm=mm, dd=dd, s=ref_tod, rc=rc )
 467     call shr_cal_ymd2date(yy,mm,dd,ref_ymd)
 468     if (ChkErr(rc,__LINE__,u_FILE_u)) return
 469     call shr_timeStr( refTime, simRef )
```

A1: currTime and startTime use the beginning of time step, but stopTime use end of time step. simStart and simEnd (mizuRoute variable) use the beginning of time step (and for restart, simStart is restart time)

Q2: Does cime need to be downloaded?? 

A2: No need any more. Externals.cfg can be modified to exclude cime and mct and mpi-serial is not needed for stand-alone.


# Mar 13th, 2024

1. talked to Shervan about building model using existing libraries. Makefile change needed.
2. manage_external will be replaced with git submodule and be prepare for this.  maybe no need for cime anymore, need only pio. no need for mpiserial.
3. work on finishing flooding, and managed reservoir turn on/off for lake.


# Feb 14th, 2024

Path to update mizuRoute in CTSM and CESM

1. Update ctsm add_mizuroute branch on izumi make sure works with the 5x5_amazon
1. Then you'll be able to use that when mesh files are replaced by hand for a case (on izumi and derecho)
1. Add the new mesh files into the ccs_config branch. 
1. make a PR for ccs_config
1. make a PR for cmeps
1. Make a PR in cime to fix testing.
1. Those PR's come into CESM
1. I'll test a candidate version of mizuRoute on izumi and Derecho
1. make a mizuroute tag (Naoki needs to do)
1. the mizuroute tag goes into CESM tags
1. bring the mizuRoute branch into CTSM

During this process Naoki will be making other mizuRoute tags, and they will be brought into CESM when they are done
as well as CTSM after we get to the last step.

**PIO writing bug **

Try PIO with regular netcdf (set pio_type to netcdf, currently hard-coded to pnetcdf in globaldata.f90)

when pio initialization, set some of these parameters

change PIO bufffer

Results in group case_last
	PIO_SPEC_FILE: /glade/work/erik/ctsm_worktrees/zendersource/ccs_config/machines/config_pio.xml

Results in group run_pio
	PIO_ASYNCIO_NTASKS: 0
	PIO_ASYNCIO_ROOTPE: 1
	PIO_ASYNCIO_STRIDE: 0
	PIO_ASYNC_INTERFACE: ['CPL:FALSE', 'ATM:FALSE', 'LND:FALSE', 'ICE:FALSE', 'OCN:FALSE', 'ROF:FALSE', 'GLC:FALSE', 'WAV:FALSE', 'ESP:FALSE']
	PIO_BLOCKSIZE: -1
	PIO_BUFFER_SIZE_LIMIT: -1
	PIO_DEBUG_LEVEL: 0
	PIO_NETC
PIO_BLOCKSIZE: -1
	PIO_BUFFER_SIZE_LIMIT: -1

<entry id="PIO_BLOCKSIZE" value="-1">
      <type>integer</type>
      <desc>pio blocksize for box decompositions</desc>
    </entry>
    <entry id="PIO_BUFFER_SIZE_LIMIT" value="-1">
      <type>integer</type>
      <desc>pio buffer size limit for pnetcdf output</desc>
    </entry>


See CTSM #1206 for how lake evaporation precipitation is passed 
issue #157


# Jan 3rd, 2024

- Replacing manage_external with git submodule soon. both cesm-coupling and standalone. Look at #450. no action needed 

- MOSART refactor happening (Mariana is doing) and may want to look at new code structure. Look at.  No immediate action needed

- Erik is working on CTSM branch add_mizuRoute (Erik folk) so that it works on derecho after tagged.  Have to be aware of all (CTSM CMEP CDEP) updates so need to check the simulations (make sure no mapping error, etc.).  Waite for Erik to work this out. 

- Need to check with Brian Dobbins about Docker.

- two PRs  #448(Erik add comments and then merge after the fix) #449(in progress)

- Mesh area. does it need to be in mesh or converted from sq-meter to sq-radian inside the code.  Put area in sq-radian in mesh and used this instead of area (sq-meter) from river network data.  Need to look into how the area in mesh is read in (now it is not read)

- I will keep mizuRoute input data (network and mesh) in my personal directory. and put them in cseg directory after tested to avoid many (incorrect) data there



# Dec 6th, 2023

- How do you use CESM-Lab to run an I compset with mizuRoute?
- How do you do docker on Derecho?
- can docker image work within some model workflow (standalone mizuRoute, maybe coupled with other models)?

# Nov 22th, 2023

- new tag: [cesm-coupling.n02_v2.1.2](https://github.com/ESCOMP/mizuRoute/releases/tag/cesm-coupling.n02_v2.1.2)


- Talk about Docker for Brian on Dec 6th (I gave him a testCast case).


# Nov 8th, 2023

- ctsm-mizuRoute (nag compiled) on izumi with the updated PR431 (remove pointers for io_desc_t data). 

  Erik tested it and test passed, so merge it and tag it. Erik is running test on Cheyenne.

- is CTSM running on Derecho?  mizuRoute compilation on Derecho too.

  For CTSM, see CTSM issue #1995. For mizuRoute, see issue #417.

  For stand-alone mizuRoute, need to update manage_externals. instruction : https://github.com/ESMCI/manage_externals/wiki#including-manage_externals-in-other-repositories.  use manic-1.2.23 (instead of manic-v1.0.0 in the instruction)


- mizuRoute build instruction for novice (standalone). 


- Docker (standalone)?

  look at CTSM docker for NEON site configuration in youtube. Brian Dobbins did for this.
  https://www.youtube.com/watch?v=xl73eC0VnMU&t=120s

- Naoki will need to be able to setup ctsm and run on izumi

  
cesm-coupling branch default?? think about it.


# Oct 25th, 2023

Will make another tag on mizuRoute.  Erik will perform a suite of tests before mergin current PR [#431](https://github.com/ESCOMP/mizuRoute/pull/431)

Naoki will also run a few tests.  

Current cesm-coupling branch (as of Oct 25th 2023) should be identical to [cesm-coupling.n02_v2.1.1](https://github.com/ESCOMP/mizuRoute/releases/tag/cesm-coupling.n02_v2.1.1) if irrigation in CTSM is off. 

Then, everything is fine. merge PR [#431](https://github.com/ESCOMP/mizuRoute/pull/431). We left note on pioSystem definition in issue #438.
if the tests fails, fix it before tag



# Oct 12th, 2023

* Update on Externals.cfg (and cime) for pio version.

  Updated to cime6.0.156 and pio2_6_2 in mizuRoute/Externals.cfg (no need to update mizuRoute/cime/Externals.cfg)

* How to deal with pioSystem (if using cesm-coupling, it is pointer, but if using standalone, it is variable)

  Try making pioSystem as pointer and pioSystem input argument used in subroutine (mostly pio_utils) needs to be pointer too. 

* Every time PIO writes restart files, memory seems to increase.

  run ctsm-mizuroute with various restart and history write option so med.log file writes memory usage. and then maybe talk to Jim

* Derecho setup

  See for some information for ctsm: https://github.com/ESCOMP/CTSM/issues/1995
  mizuRoute can be compiled with intel and cray-mpich. used thes modules.

  ```
  1) ncarenv/23.06 (S)   3) intel/2023.0.0        5) cray-mpich/8.1.25   11) proj/8.2.1  15) netcdf/4.9.2  17) cmake/3.26.3
  2) craype/2.7.20       4) ncarcompilers/1.0.0   8) udunits/2.2.28  10) fftw/3.3.10  14) hdf5/1.12.2   16) parallel-netcdf/1.12.3
  ```

  For debug mode (MODE=debug), need to turned off MODEARGS := #--enable-debug in lib/Makefile. cmake does not like --enable-debug. This will compile pio without debug mode, while mizuRoute is compiled with debug mode

* website using github page (any expert?) 

  Did not talk about this

# Sep 29th, 2023 with Dave. L

- Talk about new mapping problem we ran into.
> > - help from Bill/Mariana was critical, would still be working on it otherwise
> > - reasons for it: lack of error checking (including error checking that was in MCT driver),
> > lfrac field in ROF was wrong (inland varied outside of ==1, up to 1.9 where 1.+small is max
> > expected)
> > - things to change. This points to problems in our SE for CESM and even more issues with making
> > CESM an even bigger effort. unit-testing, failure-testing, and breaking up code to make it understandable
> > are going to be more important. We came from an environment where we expected people to be familiar with
> > the entire body of code that they worked on (Naoki for example can do anything with mizuRoute and quickly
> > find problems inside of mizuRoute, but when coupled to the complex CESM system with code he's not familiar
> > with (and which I'm more familiar, but not expert in) we struggle.
> > - https://docs.google.com/presentation/d/1PCrTxui7ENsnHoYdBN7DiiY1gZziL1PchMAssGER8Fw
- Naoki re-run ctsm-mizuroute with HDMA network and HDMA-lake, w/ irrigation (unlimited and limited by rive volume) and w/o irrigation. Look at the results with Sean (feedback looks reasonable) 
- Ocean coupling, had meeting have list of things to work on (See Aug 2nd list below), Sean is getting us one thing
- Lake coupling, Erik hasn't gotten to it, the mapping problem needed to be solved first
- Things to do: bring changes into CMEPS, update tag in CESM, update to latest for CTSM
to bring it in there
- For Erik's time, plan to fix current problem, and then delay work until Decemberish time-frame. Need
to work on SLIM in October (and finish it), Dust in November, mizuRoute next month...

# Sep 27th, 2023

Erik was able to produce correct mapped lfrac and remapped runoff in coupler history file with hist test case (including modified med_fraction_mod.F90). 

# Sep 19th, 2023 with Bill. S

Talked about the remapping issue. Erik/Naoki tested with modified CMEPS code (maptype = mapconsd -> maptype = mapconsf in med_fraction_mod.F90, only for ROF), and it appears that lfrac as well as runoff is mapped to ROF hru correctly. 

Naoki will re-run with this modified code and update all the CTSM-mizuRoute runs, and these are a set of the cases

| case name                             | lake | irrigation                                         |
| --------------------------------------| ---- | ---------------------------------------------------|
| f09_f09_mg17_mosart                   | no   | no                                                 |
| f09_f09_rMERIT_mg17                   | no   | no                                                 | 
| f09_f09_rHDMA_mg17                    | no   | no                                                 | 
| f09_f09_rHDMAlk_mg17                  | yes  | no                                                 | 
| f09_f09_rHDMAlk_mg17_irrig            | yes  | yes, limit by river volume                         | 
| f09_f09_rHDMAlk_mg17_irrig_groundwater| yes  | yes, limit by river volume, taken from groundwater |
| f09_f09_rHDMAlk_mg17_irrig_unlimited| yes | yes, unlimited source | 
            
Enable mizuRoute to run at a specified time step independent of coupling frequency (PR #429). so far mizuRoute runs at the same as coupling frequency.  


# Sep 13th, 2023

From last week
> Naoki:  Make two runs with hcru_hcru_mt13 grid and I2000Clm50SpMizGs compset. One is use online mapping, and another one is to use mapping file input (need to convert stand-alone mapping netCDF to SCRIP format). 

I put the new slide on issue, and I will make runoff difference maps 


> Erik: is modifying CMEP and outputting land fraction (med_frac_rof_lfrac). Naoki needs to visualize the results.

Erik needs more time to look into this

**Bigger question**

* is lfrac for runoff normalization needed??
* Creating new network with simplified catchment so we can do ESMF mapping.

Change cpl code to incorporate different simulation time step.  now simulation step is set to coupling time step. 


# Sep 6th, 2023

Naoki:  Make two runs with hcru_hcru_mt13 grid and I2000Clm50SpMizGs compset. One is use online mapping, and another one is to use mapping file input (need to convert stand-alone mapping netCDF to SCRIP format).

Erik: is modifying CMEP and outputting land fraction (med_frac_rof_lfrac). Naoki needs to visualize the results.

 

# Aug 30th, 2023

Talked about TSS website pointing to mizuRoute (need one sentence that link to mizuRoute website, which may need to be created)

Sean is looking into Greenland and Antarctica river network based on DEM, but just can test ocean-river coupling without these landmasses.

For the runoff regridding issue, try without normalizing remapped runoff by land fraction to see if imported runoff spatial pattern is good.

Computing ROF catchment area in radian^2 (divide area in m^2 by earth radius - 6.37122e6 m)


# Aug 16th, 2023

A few issues identified: 

Runoff mapping issue again! Overall mediator maps runoff correctly but if you zoom in some of areas, some unexpected remapped-runoff spatial pattern (especially for hrus completely covered by CLM box). This is seen more in HDMAlk but also seen in HDMA to less degree.  This is not severe as the wrong mapping seen in Jan 2022. reopen issue #xxx. Maybe turn on coupler history file to output import/export variables between lnd and rof.

Potential memory leak. Every time history files and restart files are created, the memory increase, even after cleaning pio decomposition and close file. Will create a pio toy model to demonstrate (use the latest PIO and version used in mizuRoute)

connected lake to the other river routing methods, but will give warning in a case script so this is still experimental.



# Aug 9th, 2023

Check how irrigation is on in CTSM.



# Aug 2nd, 2023 (with Sean and Mike Levy)

We talked about the two grids that mizuRoute has and the challenges that they both will likely give. We need to make sure the small square one has the correct area's on it, and when we use nearest neighbor regridding that it works correctly. Also the complex grid might not be able to be used in Brian Kauffman's smoothing tool. As Mike explained the smoothing tool does a nearest neighbor remapping to the ocean, and then there is a ocean to ocean smoothing that happens. We also wonder if this can happen online by having CMEPS do a nearest neighbor mapping and then apply the smoothing map.

We thought that islands that mizuRoute has won't be a problem. But, we are concerned about Greenland and Antarctica because these are sensitive areas for the ocean model.

So these are the action items I saw:

- [ ] Erik: Get a SCRIP grid to Mike of the simple grid
- [ ] Erik: Test using ESMF nearest neighbor on the complex grid to see if that will work.
- [ ] Mike: Let us know if Brian Kauffman's tool is likely to work for this case.
- [ ] Mike: See if Brian Kauffman's tool will work with the simple grid
- [ ] Mike: Create an issue in CMEPS about doing the smoothing online
- [ ] Erik: Get a PR to CMEPS with the grid alias and the smoothed river to ocean mapping file
- [ ] Erik: Get a PR to CESM with a compset for this configuration with mizuRoute and MOM (we can still test without this by using a long compset name).
- [ ] Naoki: Look into merging the MOSART grid into the mizuRoute HDMA-lake grid over Greenland and Antarctica (Sean will help with this)
- [ ] Sean: Look into creating a mapping over Greenland and Antarctica based on a DEM that he has.
- [ ] Naoki: Look into other options of handling Greenland and Antarctica.

Some of these things may not work out, so we might have to meet with ESMF people or rethink the plan. So we'll meet again when we get to the next step or get stuck.




# July 26th, 2023 (with Dave)

We went through some diagnostic plots in Jupiter notebook to evaluate several ROF cases (rHDMA, rHDMAlk, mosart)

### next steps
- run with irrigation on
- evap, and precip coupling
- setup meeting with ocean group to explain what mizuroute grid looks like, and evaluate what needs to be done for coupling with MOM, and how hard it is
- improve direct-to-oulet speed (currently too slow)
- Greenland Antarctica, maybe use direct-to-ocean (so no need to do anything?)
- Look at cost estimate (high res, low res network, and with different simulation time step)
- Decide default option (rHDMAlk)
- notebook github (or improve usability)

# July 18th, 2023

Finished running those 4 cases from 1960-1999 where D19 data has the most valid flow data across the globe.

Now working on plots.

will merge [#391](https://github.com/ESCOMP/mizuRoute/pull/391) and [#408](https://github.com/ESCOMP/mizuRoute/issues/411) after Erik do final test. and tag mizuRoute


# June 28th, 2023

- Ran mizuRoute and mosart for 20 years. see /glade/u/home/mizukami/proj/ctsm-mizuRoute/run_case

  f09_f09_mg17_mosart  
  f09_f09_rHDMA  
  f09_f09_rHDMAlk_mg17  
  f09_f09_rMERIT_mg17

  I will evaluate the results

- Go through Erik pull request #391 (to be ready to be reviewed soon)

- Go through abstract routing methods #405 (will be ready to be merged)

To see testlist ->

1. mizuRoute/cime_config/***.xml

2. use a script

```
cd CTSM/cime/scripts. 

##(--xml-compiler intel --xml-machine cheyenne)
./query_testlists --xml-category mizu 

./query_testlists --xml-category mizu --count -> gives you a number of tests
```

To run testlist ->
```
cd CTSM

#(no comparison with base simulation)
./run_sys_tests -s mizu --skip-compare --skip-generate

if you compare with baselines, need to provide location, /glade/p/cgd/tss/ctsm_baselines/ctsm5.1.dev114.mizu, can compare with baselines.

./run_sys_tests -s mizu --c ctsm5.1.dev114.mizu --skip-generate (no generation of baselines.  need a permission to store baselines, but compare tag, ctsm5.1.dev114.mizu)
```

# June 7th, 2023

* abstract interface.



* time management - sub-daily incrementing time variable (especially unit of day) gets slight off from the exact time stamp because of fraction of day. PR [#398](https://github.com/ESCOMP/mizuRoute/pull/398) fixes this. 


* Create case with latest codes.  regional case work??
  
   Right now ./create_new_case works with certain ROF grids. Grids not working are MERIT, cru_cru (will have to point the path to the correct grid)


# May 31st, 2023

Think about configuration file (now non-standard control file, but how the people like this?)

* current test status.

```
Test summary
35 Total tests
31 Tests passed
0 Tests compare different to baseline
31 Tests are new where there is no baseline
0 Tests pending
4 Tests failed
```

```
ERI.nldas2_nldas2_rHDMA_mnldas2.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-default	  COMPARE_base_hybrid COMPARE_base_rest 		EXPECTED
ERP_D_P1x25.5x5_amazon_r05.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-default	  RUN		EXPECTED
ERS_D_Mmpi-serial.5x5_amazon_r05.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-default	  COMPARE_base_rest 		EXPECTED
SMS_D.5x5_amazon_rHDMA.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-5x5_amazon_rHDMA	  RUN		EXPECTED
```

* pull-request Including t_bound variable in a history file and resulting changes [#394](https://github.com/ESCOMP/mizuRoute/pull/394)

* time management - sub-daily incrementing time variable (especially unit of day) gets slight off from the exact time stamp because of fraction of day


# May 24st, 2023

* Talked about the status of testing Erik is doing. almost done.

* To start with ocean coupling, first trying creating mapping file between ocean mesh and rof centroid mesh with ESMF nearest neighbor

* Talked about creating abstract network routing (abstract class) and extend this abstract class to incorporate specific routing methods. This would reduce number of lines and simplify the codes (irf_route.f90, kwt_route.f90, kwe_route.f90, mc_route.f90, dfw_route.f90)

# May 17st, 2023



# May 10st, 2023 (with Sean and Bill)


* MizuRoute doesn't handle ice-flow. Is it acceptable to pass ice direct to ocean in place?  
 MOSART does not do anything = no route and all the zero in MOSART variable. Still have to move ice directly to ocean. Use direct-in-place and pass it to coupler. The coupler know which ocean grid based on nearest neighbor. maybe make sense to use direct-to-ocean for ice?

Maybe good to talk to Kate(?) about ice runoff from glacier (maybe only Greenland ice sheet). see https://docs.google.com/document/d/1W_Oq8A7T1kZ5eZtK0wQmrYJVAqWslVxE5BZ2CGjkLZ4/edit
 
* Are we handling all the negative flow as well as MOSART?
 The same as ice. QGWRL and irrigation flux can be negative and if negative flow is encountered, it use direct-in-place (to send it to ocean) or direct-to-outlet. For irrigation, there is a check to limit irrigation demand (i tried it before in mizuroute)

* Do we need to assess the global river budget for mizuRoute? Including if water is conserved in remapping? Is this done for MOSART or RTM?

Ocean model usually run for long time and see if water is losing or increasing (Keith is usually doing). Can get coupling variable to compared to RO variable.  

* Who is the ocean contact we should work with to make sure mizuRoute works coupled to the ocean model? Mike Levy?
Gustavo for mapping. Theoretically (technically) unstructured->ocean grid is expected to work. The biggest work is to create mapping between mizuroute grid and ocean grid. Use nearest neighbor mapping? see doc -> https://escomp.github.io/cism-docs/cism-in-cesm/versions/master/html/new-grids.html#generating-glc-ocn-mapping-files and issue https://github.com/ESCOMP/CMEPS/issues/334.

ROF->OCEAN. there is no overlap, so get nearest ocean grid box for each ROF grid.

* What needs to be done to MizuRoute to enable coupling to Hillslope CTSM?    
No need to do.


Talked to Sean before the meeting: 

* Connecting CTSM-hillslope to mizuRoute sounds easy. Delayed runoff via hillslope process is stored in qover and qdrai gets zero and both are passed to coupler. Turn off mizuRoute overland routining when hillslope is on

* flood can be done, and feedback to land model (now flood is zero)
1. create new river parameter-bankfull depth (look at Yamazaki MERIT hydro data for this, and there may be river width data as well)
2. iterate reach routing. First round gets river height, and if this exceed, compute flood volume, and then adjust river outflow based on  



# May 1st, 2023 (with Dave)

Items:

* let's talk about qgwl split into qgw and ql (lake precip and evapo) to see if this is good way to handle lake water balance.

* Mapping issue is resolved (caused by coupler (CMEPS) changes)

* Every time mizuRoute is updated, need to run test list (we have setup and revisit this)

* tag mizuRoute and getting mizuRoute branch in CTSM into main CTSM branch.

* global domain test.
 

# April 26th, 2023

Pull request [#363](https://github.com/ESCOMP/mizuRoute/pull/363/files)

Complete history restart capability (has not pull-requested yet). Need clean-ups (maybe separate pull request)
- using select type to compact the subroutines with different types for module procedures.  
- need only one pioIOsystem for restart and history writing and reading? -> need only one initialization for PIO reading, writing history and restart
- type conversion from double to single before writing history variable. -> instead of storing sp in code, everything stored in dp and when writing with PIO, tell which precision is used. 

Regional ctsm-mizuroute setup (klamath, S. Asia)

***
# April 12th, 2023

Items to talk about:

* pull-request #361  (separate answer change part from non answer change part)

* let's talk about qgwl split into qgw and ql (lake precip and evapo) to see if this is good way to handle lake water balance (with Dave)

* how to create case (not test case)?  Yes, use ./create_newcase --case CASENAME --compset COMPSET --res GRID

* To test longer run w/ and w/o lake and compare with MOSART for global discharge (at discharge sites)

* short-term funding (due on 14th)

* question on CLM - PFT and CFT sum.  NatVeg has to sum to 100% and CFT has to sum to 100%.   landunit = PFT+CFT+glacier+wetland+urban+lake 100%
 
# April 5th, 2023

Merged pull-request #360 and #345

***
# March 28th, 2023

Erik updated CMEPS so it now reads the mapping files (it is temporary). I tested with updated CMEPS over PNW cases, and confirmed that runoff is mapped properly now.  Erik mentioned new mizuRoute tag is needed to incorporate this into more permanent CTSM/CMEPS changes. 

Naoki tested global HDMA case and confirmed mapping is not working.

Erik and I reviewed pull-request #353 - flexible output frequency capability.  Erik approved it and I will merge after addressing the few minor comments (to-do)

***
# March 15th, 2023

Going through the cmep code to figure out where lnd2rof re-gridding occurs.

In component/cmep, created new branch called "rofregridtesting" and added ESMF_FieldWriteVTK in med_phases_prep_rof_mod.F90 before the med_map_field_packed call (re-gridding is happening there), but got compiling error so need more guidance from Bob.



***
# March 10th, 2023

Go through Erik reviews on pull-request [#336](https://github.com/ESCOMP/mizuRoute/pull/336) (make simulation time step independent of runoff time step).

Continue discussing how to debug mapping error with Bob. so no real progress on this.  See issue [#339](https://github.com/ESCOMP/mizuRoute/issues/339)

***
# February 15st, 2023

Worked on regional setup. Here - Pacific Northwest (PNW) case. 
subsetting river network data, land model surface and domain/mesh data. 
Creating mizuRoute centroid mesh, weight file

To create case for regional setup, 

`./create_newcase --case HDMA-lake_pnw --compset I2000Clm50SpMizGs --res CLM_USRDAT --user-mods-dirs /glade/work/mizukami/mizuRoute_data/ctsm_test/hdma-lake_pnw/user_mods --run-unsupported`

store regional mizuRoute data (network, mesh and mapping file) under `/glade/work/mizukami/mizuRoute_data/ctsm_test/hdma-lake_pnw/`

This regional setup (PNW) is for debugging mapping issue seen in rHDMAlk, but useful for basin hydrologic study.

***
# February 1st, 2023

HDMAlk mapping issue not resolved yet.  Need to talk to someone to get advice...

create subset domain HDMA-lake grid to test.

grid name = <atm-grid>_<ocn-grid>_<river-grid>_<ocn-mask>
e.g., 
nldas2_nldas2_rHDMA_mnldas2, f09_f09_rHDMA_mg17

***
# January 25th, 2023
Joint with Naoki M., Dave L., Erik K.

- alias names including lake
- averaging
- LMWG talk
- Lake work
- Budget check
- Diagnostic tools?

***
# January 11th, 2023

Merged Shervan's pull request. water abstraction from evaporation may cause water balance error when lake water volume is smaller than evaporation. 

***
# January 4th, 2023

* LMWG workshop short abstract checked

* time-average output. 

  Almost finished coding and some testing. There are bunch of rules for time averaging associated with simulation step, history file frequency. Restart reading has not been implemented.

  Q: Does restart information on aggregated field needs to be written always or just continuous run?

  A: CTSM/CESM uses _rh_ files that only include aggregated fields and number of time steps, separated from _r_ file. They are only output when needed.
  If _h0_ is monthly, then _rh0_ would be only be output if it wasn't on a month boundary.

* test data for stand-alone mizuRoute.

  check out https://git-lfs.com/
  For Cheyenne, need to load module

  CTSM example:  python/ctsm/test/testinputs has some test files that we use lfs to manage.
  
  or explore other options (putting mizuRoute git repository etc.)

***
# December 21st, 2022

* branch protection. is it good to set and what restrictions? https://github.com/ESCOMP/mizuRoute/settings/branches.

* Fortran questions: MOSART uses pointer in derived data type member. dose this help reduce memory?

* PIO_Sync: what is benefit of using this??

* output time-aggregated variables. 

  * Current: specified in control file -> NewFileFrequency (daily, monthly, yearly and single) tag and direct T/F for each variable.

  * Using namelist (similar to CTSM) good idea?   how to maintain backward compatibility.

Decided to output one history file with user specified time average (average only for flux and volume, could be instantaneous for volume)

***
# December 14th, 2022

1. [x] Issue #330 was not closed by merging PR #329 (this is because trying to merge into non main branch. so need to close manually).

Now, ctsm-mizuroute with lake works so Naoki will test and look at results.

1. [ ] To get ready for the latest setup, I will have to fetch and merge CTSM update branch (add_mizuroute branch name from Erik repo) including ccs_config and run manage external, and also need to update mizuRoute cesm-coupling.  the ccs_config branch is mizuroutelakegrids

1. [x] I will inform Will that I am interested in updating ctsm mizuroute with lake in winter workshop or maybe CLM meeting (if there is free time)  mid-late January.  Need to sign up sheet for presenter (will be distributed in the end of December 2022)

1. [ ] Erik continues working on passing Precp and Evap and once these are passed and used for lake water balance, it is ready for merging into CTSM main branch.

 
***
# December 9th, 2022
Alias name finalized:  use full acronym _rHDMA, _rMERIT, _rHDMAlk, _rUSGS.

If different version or resolution (defined by minimum hru area), think about later.

Vector river network resolution may use minimum catchment area. 

Erik is updating CTSM branch (it will have new alias name including _rHDMAlk, and new config name convention, e.g., f09_f09_rHDMA_mg17
instead of f09_f09_mg17_rHDMA). and let me know. 

 

***
# November 30th, 2022

Debugging Erik's HDMA-lake runs:
1. update on river-lake network (hru id order needs to be matched with mesh), and point to correct one (was wrong network)
2. control file change - need to add is_lake_sim tag to switch on/off the lake.

Looks like mizuRoute with HDMA-lake network is running. 
Next step is to update PR #329 (include is_lake_sim tag in control file) and run with lake on.


***
# November 23rd, 2022

Talked about grid alias and case name for mizuRoute HDMA with lake configurations for cesm
We suggest `rHDMAlk` as alias name, and `HDMA_lake_mz` for case name.

After incorporate these names in to cesm, update ctsm (fetch and merge) and run manage external. 
./manage_externals/checkout_externals ccs_config

Erik give a final instruction


# November 9nd, 2022

Started creating river lake dataset. 

New grid alias names.
1. `hcru_hcru_mt13_rHDMALake`
1. `f09_f09_mg17_rHDMA`
1. `19_f19_mg17_rHDMALake`

possible component name: `HDMA-LAKEmz`

* ESMF mesh was created: /glade/work/mizukami/ocgis_conversion/output/ESMF_unstruct_HDMA_hydrolake_global_square.nc

* Three ESMF mapping files need to be created - 1) hcru vs HDMA-LAKEmz, 2) fv1.9x2.5 vs HDMA-LAKEmz and 3) fv0.9x1.25 vs HDMA-LAKEmz

* Network: Network_topology_HDMA_HydroLake_v1.nc

If you call lake alias when creating case, will have to adjust control file, so lake mode is on in mizuRoute

***
# November 2nd, 2022

Global water balance error check ([PR #326](https://github.com/ESCOMP/mizuRoute/pull/326)).  Need to test with CTSM

To-Do: create HDMA-HydroLake catchment mesh for CESM.
       evaporation and precipitation import through NUOPC

***
# October 19th, 2022

Met with Dave. Three items to focus on for the rest of year.

1. Budget check: Look at RTM also and compute and print out global error [m3] and abort if it is greater than 10-6. Some work in mizuRoute (PR #319) is done and finish this up.

1. Lake implementation: focus land-only coupling. This is the highest priority. The target date for finishing this is end of Nov. plan to show some results in CTSM science meeting (some time between the end of Nov and beginning of Jan) and winter CESM workshop. The results == comparison of discharges (big river) between 1) mizuroute and MOSART and 2) mizuRoute w/ lake and w/o lake, computing cost, and so on. 

1. Temporal aggregation: higher priority to improve usability especially for longer run.

1. Diagnostic tool is useful.

***
# October 12th, 2022

Met with Sean and went through this ppt (0.5 degree routing with MOSART and mizuRoute). [ctsm_irrigation.pptx](https://github.com/ESCOMP/mizuRoute/files/9769009/ctsm_irrigation.pptx)

Sean is setting up HUC12 CTSM over western US (Naoki share NLDAS domain HDMA catchments with Sean to see if he can simplify the HDMA catchments so that online mapping is possible in CTSM).

Naoki is working on water budget analysis similar to MOSART.

***
# October 5th, 2022

* Setup 0.5 degree gridded network for mizuRoute with various CLM grids. No need to create alias
When you create a case, specify only clm grid like `f09_f09_mg17` or case name like `./SMS_Ly3.f09_f09_mg17.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-default`

* Update CTSM branch mizuRoute is now pointing to.

* New pull request #315 to finish up direct_to_outlet. Erik reviewed, so merge after address the comments. 

* How to create mosart case use compset I2000Clm50Sp e.g., `SMS_Ly3.f09_f09_mg17.I2000Clm50Sp.cheyenne_intel.mosart-default`

* Erik started working precipitation and evaporation import into mizuRoute from CLM in cmeps

* How to evaluate water budget... See Sean after 0.5 gridded runs finish (next week)

***
# September 30th, 2022

To-do lists

* Setup 0.5 degree gridded network for mizuRoute with various CLM grids. Create alias

* Update CTSM branch mizuRoute is now pointing to.

* Merge pull request #313

* (a month to few months goal) Pass precipitation and evaporation for lake, and also start looking at new river-lake data.

***
# September 23th, 2022
initial code - direct_in_place, direct_to_outlet

Need to evaluate the simulation (what should I look at)

direct_to_outlet is slow.  need to optimize the algorithm

[ctsm_irrigation.pptx](https://github.com/ESCOMP/mizuRoute/files/9637024/ctsm_irrigation.pptx)

After meeting with Dave, we decided to do the followings:

* Run mizuRoute and MOSART with 0.5 degree gridded network (both MOSART and mizuRoute gridded network has the same flow direction, and land mask), and compare the simulations w/ and w/o irrigation and w/ and w/o irrigation threshold, and negative flow handling option.
* Run the results with Sean.  if qualitatively similar, move on to lake implementation. 
* Then maybe come up with better evaluation strategy for irrigation, and negative flow handling 
* Implement water budgets in mizuRoute.
* Implement direct_all_outlet (bypass routing and send all the flow to the outlet). Sean's suggestion a few month ago


***
# September 14th, 2022

Initial version of direct_to_outlet option is completed. mizuRoute domain decomposition can assign tributaries and their mainstem where outlets of the tributaries are located to different tasks, so MPI communication is used to send negative runoff to the outlet (from one task to another). 

Tested with two LND-ROF grids: `f19_f19_mg17_rHDMA` and `f19_f19_mg17_rMERIT`. 

Need to check the simulations, then will need to speed up this process (checked the timing of direct_to_outlet option. over 90% of total rouitng time is spent on sending fluxes to outlets).

Also, need to turn on clm option: `limit_irrigation_if_rof_enabled = .true.` and change `irrig_threshold_fraction = ??` (check CLM namelist documentation)

***
# August 24th, 2022

### These are questions discussed:

- Difference in CLM runoff (QDRAI+ QOVER+ QDRAI_PERCH) between runs with irrigation-off and irrigation-on (see image below- 2002-06 mean runoff, run w/ irrig minus run w/o irrig). It seems to be odd that CLM runoff with irrigation on increases runoff over CLM runoff with irrigation off. Need to turn on threshold in CLM (in last meeting with Dave and Sean, I misunderstood "threshold" (I thought threshold should be on in ROF option not CLM option)?? 
![clm5_f09_f09_mg17_rHDMA_ro_irrig_comp_06](https://user-images.githubusercontent.com/5290615/186506927-16677cea-8eff-40a0-9217-ed740ec6e438.png)

- Concern about mismatch between mizuRoute HRU polygon and CLM grid along the coast line, especially the case where a CLM grid box is not overlapped by any mizuRoute HRU polygons at all. What will happen to the CLM runoff at those grid boxes?? Runoff is sent to the ocean directly (without passing mizuRoute)? The case where the mizuRoute polygon is not overlapped by any CLM grid boxes and the case where mizuRoute polygon is covered partially by CLM grid boxes are probably ok. But need to check. See Issues #301
![184195558-02329528-9360-4aa8-a5ab-1c5d2e2da843](https://user-images.githubusercontent.com/5290615/190264415-f9349dd8-cd1c-4b6e-8ae1-191a37d09c48.png)

- Need Greenland and Antarctica river network for fully-coupled run. Maybe patch the MOSART gridded network to HDMA and MERIT-hydro. MERIT-hydro has Greenland river network, not Antarctica. 

- What will happen to discharge (routed runoff by mizuRoute) that pours to the [Endorheic basin](https://en.wikipedia.org/wiki/Endorheic_basin) (e.g., great basin). For now, mizuRoute routes the runoff to the outlet regardless of whether it's outlet to the ocean or Endorheic lake. Not sure if runoff at Endorheic outlet needs to be sent to the ocean somehow?

### Other items:

- codes for `direct_in_place` for negative runoff (qgwl and irrigation) are merged at PR #297.

- now working on `direct_to_oulet` option.


# August 1st, 2022

Discussion item for next meeting:
- [x] Talk with Dave about irrigation working now
* Run SMS_Lm1.f19_f19_mg17_rHDMA.I2000Clm50SpMizGs with irrigation and no irrigation for a month (1980-01)
* [ctsm_irrigation.pptx](https://github.com/ESCOMP/mizuRoute/files/9229956/ctsm_irrigation.pptx)
* [ctsm_irrigation.pdf](https://github.com/ESCOMP/mizuRoute/files/9229957/ctsm_irrigation.pdf)

Apply limit??

- [x] Talk with Dave about VOLR for headwaters top or bottom of HRU
* mizuRoute puts runoff from CLM at an outlet of HRU (see [overall mizuRoute procedure](https://user-images.githubusercontent.com/5290615/166084159-c4f42759-9540-425e-878b-2c67840a6f12.mp4)). Because of this, reach routing is not performed at headwater HRUs, and no volume is computed.  This needs to be resolved. 

Sean said, zero volume for headwater would be probably ok, and try testing.


- [x] Talk with Dave about QGWL and how it should be handled. See #164
* Now `Flrl_rofgwl` is imported into mizuRoute, but not doing anything with it.

handling qgwl is essentially the same as irrigation. need to send negative q to ocean. 

- [x] Talk with Dave about priorities:
1.  QGRWL
1.  Lake work (need to pass Precip and ET through coupler, Erik will help with this)
1.  Lake network data (need to talk with Shervan)
1.  Send back amount of water removed from Lakes? Or is VOLR sufficient see -- #170 (this is longer term issue correct?)

Finish up QGRWL and irrigation are higher priority and make sure that water balance is close.  Implement all direct to ocean option to test all runoff from CLM == water going to ocean.  For lake, will need to work out details....

- [x] Will asked me if I need LMWG CSL allocation for 2022-2024. if so need some short paragraph for the request by Friday.

This is development work, so no worry for this (LWMG allocation would be run more for science)

# July 27th, 2022



# June 12-18 and 19-25, 2022

No meeting due to other priority (Erik) and traveling (Naoki)

# June 8th, 2022

Talked about how to turn on irrigation in CLM. Make sure if these are turned on, mizuRoute works.

CLM namelist

* irrigate = T

Other related namelist variables:

* irrig_river_volume_threshold

* limit_irrigation_if_rof_enabled

* use_groundwater_irrigation



# June 1st, 2022

Irrigation: 

Looked over irrigation part in MOSART, a few questions came up:

1. After irrigation demand is imported to ROF space from CLM, where does mosart take out the water from? Does it take water at the same location as irrigation demand (crop area)? or realistically taking it out elsewhere (e.g., somewhere upstream large water body or nearest river mainstem)?

2. If irrigation demands are too much (more than water volume in river), actual water taken out is communicated back to CLM? (MOSART does not seem to do that)

Other minor discussion:

In fortran, is it ok to supply a portion of array (i.e., array(lower:upper)) into subroutine or function argument? does compiler make and copy temporary array in memory, which likely slows down.

***
# May 13th, 2022

### gauge meta.  

Currently mizuRoute outputs discharge (and other variables) at all the river reaches in the network. I have a few global river discharge at gauges. 

* Dai, A. (2017). Dai and Trenberth global river flow and continental discharge dataset. https://doi.org/10.5065/D6V69H1T

* Beck, H. E., de Roo, A., & van Dijk, A. I. J. M. (2015). Global maps of streamflow characteristics based on observations from several thousand catchments. Journal of Hydrometeorology, 16(4), 1478–1501.

D17 data has ~900 sites (large river outlet)
B15 data has ~21,000 sites (including inlands)

Does it make sense to output only at those sites? -> would be nice to have user output options - all reaches or selected reaches at gauges.

Wish list: Create diagnostic packages. look at [examples](https://webext.cgd.ucar.edu/I20TR/clm50_r270_1deg_GSWP3V1_iso_newpopd_hist/lnd/clm50_r270_1deg_GSWP3V1_iso_newpopd_hist.1995_2014-clm50sp_clm50dev001_1deg_GSWP3V1_hist.1995_2014/set7/set7.html) and replicate this for mizuRoute ouptu, then build new hydrology specific. This is probably not high priority

higher priority is 1) irrigation, 2)enable lake, 3) tracer to route ice (snow cap in clm).  then ocean coupling

Other important task is to send total water mass back to clm.

# May 4th, 2022
Reviewed mizuRoute overall procedure and hillslope hydrology (See Apr 20th notes) for brainstorming how to couple both. If the spatial resolutions of mizuRoute and hillslope hydrology are the same, that would be ideal. if not, remapping could still work technically. 

Reviewed coding guidelines (new wiki page)

#### To-do:

Naoki: Merge #274. Work on incorporating gauge meta.

Erik: test on Izumi.

# Apr 20th, 2022
With Sean

The hillslope hydrology option needs flood information from the river model. This may require mizuRoute to use a compound channel (or use river channel depth) and compute flood volume when routed flow depth exceed the depth. The river depth for each reach as a river parameter is required, or estimated with some empirical equation, just like river width computed as a function of total upstream area now.

Will have to handle negative flow and irrigation, which are imported from CLM.  Currently mizuRoute is able to inject or extract water from any reaches. mizuRoute needs to know which reaches, how much and when (this can be from user - time series of water injection/abstraction or CLM through the coupler).

It would be good to create test case for a basin (e.g.,Columbia, Colorado River) for Sean to to be able to test CTSM-mizuRoute

[overall mizuRoute procedure](https://user-images.githubusercontent.com/5290615/166084159-c4f42759-9540-425e-878b-2c67840a6f12.mp4)

From Sean. [river-hillslope interaction concept](https://github.com/ESCOMP/mizuRoute/files/8621832/coupling.pdf)


# Apr 14th, 2022

With Dave L.

Naoki -- still trouble with the build? I did get the openmpi intel build fix PR to go into cime.

Naoki -- Tried the latest CTSM (cloned on Apr 14th) master branch, with SMS_D.f09_f09_mg17.I2000Clm50SpRs.cheyenne_intel.clm-default, and failed. 

NLDAS-USGS case may require less CPUs. I tested with SMS_P360x1_Lm1.nldas2_rUSGS_mnldas2.I2000Clm50SpMizGs.cheyenne_intel.mizuroute-default and was able to run

It would be good to talk to Sean about hill-slope and river interaction. River model needs to track, discharge, volume and water depth. water depth may be needed for hill-slope and river interaction.

# Mar 31th, 2022

NLDA-USGS issue. need to describe what happen in issue (Erik) and Naoki add the cause (need to look at the code)

Warning: external config change.  mizuRoute points to the specific tag and the lates branch is commented out now in .gitmodule 

gitHub auto close issue when merging the pull-request. Need to add close (fix, or resolve) #issue number in main comment section. Then if the pull-request is merged, the issue tagged will close.

# Mar 17th, 2022

Funding for 25% of Naoki's time for CESM work will start after May 15th. We will normally always do these monthly meetings, but will often be short for the update to Dave. The agenda will be a normal kind of standup meeting to give an update of what we each are working on, as well as anything we are stuck on, that we need to get help with.

Erik should do things needed for Naoki to make progress in mid May. One issue we identified was for the lake fields to be passed in the coupler.

# Sep 16th 2021
- [x] Dave tells me mizuRoute's importance is that we don't have in-house ROF component expertise. so hopefully mizuRoute can handle that. mizuRoute also allows us to run on HRU's which is likely important for some types of work for CTSM.  
- Ok, good to know.

- [x] cime issues and PR.   
- Included off-line mapping file in grid_config. can merge soon. 

- [x] mizuRoute issues for coupling
- mpi-serial issue 

- [x] Running with different number of threads for different components? Does that work for nuopc now?  
- yes. should be able to do. need to try.

# Sep 9th 2021
Items to talk about
1. hybrid run CTSM
2. Update on incorporating recent CTSM update


# Aug 27th 2021
Identified next tasks 
## Next task items
- [x] 1. create hcru_hcru_HDMA and hcru_hcru_rMERIT grids.
- [ ] 2. Incorporate another CTSM update.
- [x] 3. Remove time dimension from restart file, but write timing information.
- [ ] 4. Check if MPI-serial works to compile without MPI library.
- [ ] 5. Slowly work on tracer (maybe).

# Aug 18th 2021
Meeting with Jim and Mariana

PIO history file writing was resolved at [#203](https://github.com/NCAR/mizuRoute/pull/203)

pioSystem was initialized at CIME, and do not need to be initialized within mizuRoute. mizuRoute was confused between pioSystem initialized at CIME and the one initialized within mizuRoute

# May 12th 2021

1. PIO issue due to cime update in ctsm. cannot close netcdf. 

2. Area correction. issue #183. very low priority. this would be needed for inconsistent projection of the grids across the model components


# April 29th 2021

## Discussions:
1. Erik continues on CTSM updates and close to finishing testing. 
2. Naoki makes mapping file between 0.5 LND grid and river network.

# April 21th 2021
## Items
- [x] 1. ctsm update.

## Discussions:

### 1. short-archive issue
Erik will work on this and let me know. Once it is done, 1. Pull ctsm from Erik. 2. run manage_external/checkout_externals. 3. pull cime.

# April 14th 2021
## Items
- [x] 1. short archive issue.
- [x] 2. restart test with ERS issue.

## Discussions:

### 1. short-archive issue
Erik fixed. ROF name needed to be mizuroute instead of mizuRoute. merged into pull-request NCAR#181

### 2. restart test issue
Fixing short-archive issue fixed restart test. restart test passed


# April 6th 2021
## Items
- [ ] 1. restart test with ERS issue. update from Erik.

## Discussions:

### 1. restart test
Looks like cime issues and need further investigations


# March 31st 2021
## Items
- [x] 1. restart test with ERS did not go successfully (though looks like it did restart)
- [ ] 2. how to set new history frequency. 
 
## Discussions:

### 1. restart test
Just to be informative and compatible with other components. Include current time step to start in restart file, and read in and add one.
Problem in restart test is due to the ROF short-archive problem
Erik will fix and push it to mizuRoute cesm-coupling branch (in my personal).  This would fix restart test.

### 2. history file frequency.
It is more complex than I thought- history file vs restart file timing. If restart happen in the middle of month and history file is monthly, restart run writes in the existing file not new file.

Use these namelist values to control how history file is written (common way across the ctsm components)

hist_nhtfrq: the frequency of writing 
hist_mfilt:  how many of those time-samples go on the file before you finish writing.

e.g.,  if hist_mfilt = 1, only write one time sample per file. If hist_mfilt = 5 write 5 time samples on each file.

For example if frequency is daily. and hist_mfilt=365 then put daily values in a whole year worth on the file.
if frequency is yearly, and hist_mfilt=1 then that would put the yearly average for each year on one file.

mid-term plan to do this.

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