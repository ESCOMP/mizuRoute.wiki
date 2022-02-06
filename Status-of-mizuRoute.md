# As of 02-06-2022

## Limitations

- history files are yearly, monthly, daily

- restart requires the same number of MPI tasks as previous run. Otherwise, reach initialization uses the reach states at wrong reach. This is because the domain decomposition depends on the number of MPI tasks.   see issue

- restart run won't write the existing history file. it will create new history file.  see issue

- Hybrid run requires speed improvements.

- Potential memory issue in MPI only run, if MPI tasks use many cores in each node.  

- coupling is limited to one-way from LND to ROF.   


- PIO issue with gnu compiler (random failures). This has been problem for a few years now.

- Lake model takes significantly large memory usage. Potentially problem for MERIT-Hydro network (not implemented yet).