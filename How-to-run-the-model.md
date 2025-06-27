With the GeoDMS, the Network Model project scripts, and geographic source data, one can calculate traveltime matrices based on travel time or prices for Public Transport and/or private transport type (car (with and without congestion), bike, e-bike, and walking) and view and adjust the applied calculation rules and chosen parameters. Users can also update source data and set up new origin and destination locations.


# Installing components

### GeoDMS software
We recommend using the latest release of GeoDMS, such as [GeoDMS 17.9.0](https://github.com/ObjectVision/GeoDMS/releases/tag/v17.9.0) version. 

For information on how to install GeoDMS and load a configuration, look [here](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0%2C-Install-GeoDMS-GUI-and-setup-a-configuration).

### Network model project scripts
For cloning the project scripts and other configuration files, type in a git command
```
git clone https://github.com/ObjectVision/NetworkModel_PBL.git
```
Or use a Git browser such as TortoiseGit and clone the repository using the same link.
Or download the project in a .zip from [here](https://github.com/ObjectVision/NetworkModel_PBL/archive/refs/heads/main.zip).

### Source Data
The required geographic source data can be downloaded from an SVN repository managed by PBL.

# Model Configuration
Several settings are available in the `/ModelParameters`, such as the study area. The model is usually run per continent, which can be chosen in the `StudyArea_manually` parameter.  

![image](https://github.com/user-attachments/assets/9e5fb411-60ee-48d3-a45f-ed83f5d71de2)

# National projection data
The 2BURP model can be used to disaggregate built-up area and population projections. It is set up so that projections per functional area, created in the [NetworkModel_World repo](https://github.com/ObjectVision/NetworkModel_World), are read in from a Comma Separated Values (CSV) file, which can be found in `/SourceData/Claims/Read_CSV`.

# How to run the model
1. First, choose your study area in the `ModelParameters`. If changed, reload the configuration (alt + r)

![image](https://github.com/user-attachments/assets/7c76bd4c-b8a9-4f09-82c5-da14757038fd)

2. Generate pre-processed data in `/SourceData/MakeUnlinkedData/CreateFiles`. The MakeUnlinkedData location manages buttons by which pre-processed data can be created or recreated (see [[prior variable preparation]]). The CreateFiles container shows all buttons for which pre-processed data can be generated, given prior dependencies. To generate the requisite pre-processed data, double click any items that are available in the CreateFiles container. When all items are ready (the screen will show 'True' for every parameter), reload the configuration (alt + r)

![image](https://github.com/user-attachments/assets/eec86bae-e313-4df1-8ab3-8c9c2523b5fd)

3. When this process has been repeated a number of times, the d1_Allocation button will become available in the CreateFiles folder. And the actual model can be run. Make sure the `ModelParameter/Use_TempTifFiles_manually` is set to FALSE.

![image](https://github.com/user-attachments/assets/92184e02-74f6-4a31-8f7c-0c3dcd95d81b)

4. double-click `/SourceData/MakeUnlinkedData/CreateFiles/d1_Allocation` or `/Analysis/Future/Store_Results/Generate_All` to generate all model outcome files and write them to tiff files. This will generate population, built-up, and degree of urbanisation grid files for all decades. The buttons in both locations start the same calculations.

![image](https://github.com/user-attachments/assets/76ec1403-ca4d-470b-8cc6-929c8fdd1258)

5. When finished, if you want to analyse the different indicators, it would be efficient to set `ModelParameter/Use_TempTifFiles_manually` to TRUE and reload. The generated TIFF files are now used instead of running the model again.
6. The `/Analysis/Future/Indicators` container can assess a range of indicators.

# Hardware requirements
- [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) and its models run on Windows 10 or later versions.
- The 2BURP model, when used to project per continent, requires at least 64GB of RAM. 
- To download and keep SourceData and store (intermediate) results, an HDD or SSD with at least 1TB free space is required.
