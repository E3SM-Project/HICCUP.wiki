- [Introduction](#introduction)  
- [Running EAM](#running-eam)
- [Running EAMxx](#running-eamxx)

## Introduction

After using HICCUP to generate an atmosphere initial condition and SST/sea-ice files, an E3SM hindcast can be created by following the steps to run a typical "F-compset" case, using one of the compsets with "F20TR" that are often used for AMIP type simulation. The "F2010" or similar compsets can also be used, and are sometimes easier to setup, especially for newly created grids.

> [!NOTE]
> Your HICCUP script should be configured to create initialization data on a scratch space because the files can be quite large, but, importantly, the data also needs to be accessible from compute nodes.

## Running EAM

The atmospheric initial condition file is specified by editing the "user_nl_eam" file found in the case directory to include:

```
ncdata = < path to hiccup atmos initial condition file >
```

The SST file and start date values also need to be specified by modifying the env_run.xml file in the case directory. The preferred method for doing this is to use the xmlchange command from the case directory as in the example below:

```shell
./xmlchange SSTICE_DATA_FILENAME=<path to SST file>
./xmlchange RUN_STARTDATE=2016-08-01
./xmlchange SSTICE_YEAR_ALIGN=2016
./xmlchange SSTICE_YEAR_START=2016
./xmlchange SSTICE_YEAR_END=2017
```

If using a python script to run the hindcast, here's a snippet of code that does the modifications described above:

```python
################################################
# python code to setup hindcast files
################################################
iyr,imn,idy = 2016,8,1
init_date = f'{iyr}-{imn:02d}-{idy:02d}'
init_file_atm = f'<path-to-hiccup-data>/HICCUP.atm_era5.{init_date}.ne30np4.L72.nc'
init_file_sst = f'<path-to-hiccup-data>/HICCUP.sst_noaa.{init_date}.nc'
os.chdir(case_directory)
os.system(f'./xmlchange RUN_STARTDATE={init_date}')
os.system(f'./xmlchange SSTICE_DATA_FILENAME={init_file_sst}')
os.system(f'./xmlchange SSTICE_YEAR_ALIGN={iyr}')
os.system(f'./xmlchange SSTICE_YEAR_START={iyr}')
os.system(f'./xmlchange SSTICE_YEAR_END={iyr+1}')

file = open('user_nl_eam','a') 
file.write(f' ncdata = \'{init_file_atm}\'\n')
file.close()
################################################
################################################
```

## Running EAMxx

EAMxx is the newer atmospheric component of E3SM written in C++ and able to run on GPUs. EAMxx introduces many new conventions, so while SST/sea-ice data can be specified the same as above, the atmosphere initial condition is specified in a slightly different manner. The command  below can be used for EAMxx cases.

```shell
./atmchange initial_conditions::filename="< path to hiccup atmos initial condition file >"
```