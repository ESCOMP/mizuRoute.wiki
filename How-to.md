# Technical instructions
* git. there are many git instruction online e.g., https://www.atlassian.com/git/glossary#commands


## how to tag
### version name convention

Name convention: try following CTSM: https://github.com/ESCOMP/CTSM/wiki/Tag-naming-conventions

Branch tags can be pushed to the ESCOMP/mizuRoute repo in limited circumstances - e.g., when a given code version is needed for a major set of production runs.

Example

* `BRANCHNAME.nXX_vX.X.X`
* `BRANCHNAME.nXX_BASELINETAG`

where:

* `BRANCHNAME` is the name of the branch, or some designator of the purpose of this tag.
  * This name should NOT begin with any of these prefixes:
    * `release`
* This name should NOT contain any of these characters (which are used as separators in the full tag name):
  * `.`
  * `_`
* `nXX` is the tag version number along this branch; this should just be incremented when a new tag is truly necessary (e.g., not for every commit along this branch)
* `BASELINETAG` is the baseline tag on a release branch or main-dev that this tag is up-to-date with. For example, this could be `release-5.0.15` or use `vX.X.X` format

Example: `cesm-coupling.n01_v2.0.1`

release is for more stable more highly tested configurations. For CTSM we only release public versions that we tag as "release-*". You can also tag a release as "pre-release" which we do for release tags that aren't in a CESM release version.

### git commands to tag the commit with version name (tag_name) and annotation (-a option)
```bash
git checkout <branch_name>
git tag -a <tag_name>
git push <remote_name> <tag_name>
```

e.g., for serial code (main branch)

At local git repository (in terminal), 
```bash
git fetch ESCOMP
git checkout main
git rebase ESCOMP/main 
git tag -a v1.2.2
git push ESCOMP v1.2.2
```

For tagging, you may push it to the upstream remote repository(so here it is ESCOMP/mizuroute.git).

### Note on annotated tag

The "-a" means an annotated tag that has you add the description of what you are doing. This is recommended for tags. Without -a flag, tag will be "unannotated" or "lightweight" tags. Annotated tags are better because they also do a commit for them. So you see a hash for the specific commit in the commit log for the tag, and not just a pointer to the commit the tag points to. Doing a "git describe" also shows the annotated tag that it's closest to by default. You can add arguments to see it for lightweight tags, but you have to add it.

### Tracking the changes

Use [this](https://docs.google.com/document/d/17Mmad31zFXYg7pZ-i2DrNKAuVVGF82A_n4pwSvtiQh8/edit?usp=sharing) to keep track of what has been done from the previous tag.


This page is adapted from https://github.com/ESMCI/cime/issues/2817

## how to run debug mode using ARM FORGE
# Setup ARM FORGE

First, install ARM Forge on your local computer from [arm site](https://developer.arm.com/tools-and-software/server-and-hpc/downloads/arm-forge)

On cheyenne, load ARM FORGE if it is not loaded. Be sure to load the same version as client version installed on your local computer

`module load arm-forge`

On your local computer, open ARM FORGE and connect to chyennne (you will need to setup remote launch settings. see [CISL web documentation](https://arc.ucar.edu/knowledge_base/72581460#RunningDDT,MAPandPRjobs-Clientinterfacesetup))

For more information, see [CISL web documentation](https://arc.ucar.edu/knowledge_base/72581460)

# Create a case CTSM with mizuRoute 

Need to include "_D_" in case name to turn on debug mode. For example 

`./create_test SMS_D_Lm1.f09_f09_mg17_rMERIT.I2000Clm50SpMizGs.cheyenne_gnu.mizuroute-default -r . --no-build --queue premium --walltime 01:00:00`

Copy env_mach_specific.xml.

    cp env_mach_specific.xml env_mach_specific.xml.ddt
    cp env_mach_specific.xml env_mach_specific.xml.orig

Open env_mach_specific.xml.ddt

After Line 31 add

     <command name="load">arm-forge</command>

Replace this section (should be after <resource_limits> section) 

    <mpirun mpilib="default">
      <executable>mpiexec_mpt</executable>
      <arguments>
        <arg name="labelstdout">-p "%g:"</arg>
        <arg name="num_tasks"> -np {{ total_tasks }}</arg>
        <arg name="zthreadplacement"> omplace -tm open64 </arg>
      </arguments>
    </mpirun>
    <mpirun mpilib="mpt" queue="share">
      <executable>mpirun `hostname`</executable>
      <arguments>
        <arg name="anum_tasks"> -np {{ total_tasks }}</arg>
        <arg name="zthreadplacement"> omplace -tm open64 </arg>
      </arguments>
    </mpirun>
    <mpirun comp_interface="nuopc" mpilib="default">
      <executable>mpiexec_mpt</executable>
      <arguments>
        <arg name="labelstdout">-p "%g:"</arg>
        <arg name="num_tasks"> -np {{ total_tasks }}</arg>
        <arg name="zthreadplacement"> omplace -tm open64 -vv</arg>
      </arguments>
    </mpirun>
    <mpirun comp_interface="nuopc" mpilib="mpt" queue="share">
      <executable>mpirun `hostname`</executable>
      <arguments>
        <arg name="anum_tasks"> -np {{ total_tasks }}</arg>
      </arguments>
    </mpirun>
    <mpirun mpilib="openmpi">
      <executable>mpirun</executable>
      <arguments>
        <arg name="anum_tasks"> -np {{ total_tasks }}</arg>
      </arguments>
    </mpirun>

with
    
    <mpirun mpilib="mpi-serial">
        <executable>ddt --connect --cwd=$RUNDIR --no-mpi</executable>
        <arguments>
            <arg name="tasks_per_node"> --procs-per-node=$MAX_TASKS_PER_NODE</arg>
        </arguments>
    </mpirun>
    <mpirun mpilib="default" threaded="false">
        <executable>ddt --connect --cwd=$RUNDIR</executable>
        <arguments>
            <arg name="num_tasks"> --np $TOTALPES</arg>
            <arg name="tasks_per_node"> --procs-per-node=$MAX_TASKS_PER_NODE</arg>
        </arguments>
    </mpirun>
    <mpirun mpilib="default" threaded="true">
        <executable>ddt --connect --cwd=$RUNDIR</executable>
        <arguments>
            <arg name="num_tasks"> --np {{ total_tasks }}</arg>
            <arg name="tasks_per_node"> --procs-per-node=$MAX_TASKS_PER_NODE</arg>
            <arg name="thread_count"> --openmp-threads={{ thread_count }}</arg>
        </arguments>
    </mpirun>

Finally, copy env_mach_specific.xml.ddt to env_mach_specific.xml before case setup, build, and submit.  
    
    cp env_mach_specific.xml.ddt env_mach_specific.xml
    ./case.setup --reset --keep env_mach_specific.xml
    ./case.build
    ./case.submit
