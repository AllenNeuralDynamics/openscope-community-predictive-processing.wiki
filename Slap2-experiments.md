* 2025-03-20

Carter and Jerome ran a test with full stimulus and blank recording of slap2. 
20s long duration repeated as long as the stimuli ran. 
Stimulus: https://github.com/AllenNeuralDynamics/openscope-community-predictive-processing/commit/90074dbff8ec7e6215d78f65160ba81775b2cbb0

Goal of this is to check all files are tracking data correctly for analysis. 

Data is on /allen/scratch/OpenScope/Slap2/Data/769904/20250320025718

* 2025-03-27

First mouse experiment. This is a full integration test experiment to check for data integrity and develop processing pipeline for sharing. 

Stimulus: https://github.com/AllenNeuralDynamics/openscope-community-predictive-processing/blob/90074dbff8ec7e6215d78f65160ba81775b2cbb0/src/Standard_oddball_slap2.bonsai

Mouse id : 787727
* C57 wild type
* Injected with ASAP8 voltage indicator on January 29 2025 
* HPC injection  AAV 29.9 at 12:37 AM

Started with mice at about 9:30
Experiment done with Maedeh, Carter, Jerome. 

Water leakage occurred initially that caused delays in imaging. 
Andrew fixed it with Kwik Seal

Bonsai workflow set for 15min long. 
Paremeters fed to Bonsai: 
* Baseline 480
* Mismatch 4
* Receptive field 6

Real imaging started at about 10:45

We are imaging with SLAP2. 2 planes chosen 
Layers 2/3 cell. We are approximately in V1, this is not precisely targeted in this experiment. 
- on soma and proximal dendrites 
- Dendrites in upper layers. 

Planes are chosen by eye. 

Signal is not very strong but we do see somas and dendrites. 
Maedeh acquired reference stacks for online motion correction. 

Started experiment at 10:47
We noticed light leak onto the data. this was expected given the set-up (we did not optimize it for this test). 

Laser cooling is oscillating the fan, probably related to some feedback weight that need to be optimized. 


Ran went successfully. 
Experimented ended at 12:10.

Data is on /allen/scratch/OpenScope/Slap2/Data/787727/

* 2025-04-03

Longer mouse experiment. We are testing glutamate imaging for a 30 min long experiment (no voltage labeling).

Bonsai files was changed to have clean START and STOP logging in csv files. CSV also contains START and STOP of SLAP2 as well as SPACE BAR  frame number. 
The DIO2 port is turned on when grating starts to provide accurate alignment to grating starts. 
Stimulus has a full receptive field mapping code now pulling from a separate CSV files for all parameters. 

Stimulus: https://github.com/AllenNeuralDynamics/openscope-community-predictive-processing/blob/30a4291398f5054fcb769db5d45e388f34dcbce2/src/Standard_oddball_slap2.bonsai

Mouse id : 794237
* C57 wild type 
* Male
* born 01/7/2025 
* Injected with AAV virus to express iGluSnFR4 in V1 on 3/12
* More details: (pHp.eB) 5E12 ExP32222-hSyn-Flex-iGluSnFR4.v9601.NGR + 1E12 AAB.pHp.eB-CAG.Flex.NES.JRGECO1a.WPRE.SV40 + 6E8 AAV.php.eB-CamK|I0.4.Cre.SV40

Experiment done with Maedeh, Carter, Jerome, Kaspar

Started setting up mice at about 9:50 

Bonsai workflow set for 30min long. Paremeters fed to Bonsai:

Baseline 960
Mismatch 8
Receptive field 6
Real imaging started at about 10:00

NOTE: We should check code for Baseline/Mismatch ratio to guarantee the right occurrence probability. 

We are imaging with SLAP2. 
2 planes chosen Layers 2/3 cell. 
We are approximately in V1, this is not precisely targeted in this experiment.

on soma and proximal dendrites
Dendrites in upper layers.
Planes are chosen by eye.
Dendrites are drawn by hand in proximal and apical dendrites. 

![image](https://github.com/user-attachments/assets/de50e8a6-617b-4bc5-9da8-5bd49f6b9288)

Signal is very strong. We can clearly see somas and dendrites directly from iGluSnFR4 labelling. 

Maedeh acquired reference stacks for online motion correction.

Started experiment at about 10:39

There seems to be clear evidence of regular activity that follows the timing of the stimuli. Probably stronger at the onset of the session. 

Laser cooling is still oscillating the fan. Sounds slightly up every 20s (measured with watch), probably related to some feedback weight that need to be optimized. We expect this sound to be noticeable by mice. 

Ran went successfully. Experimented ended at 11:13.

We saw a fair amount of activity throughout. 
One issue occurred with our frame logging csv file. It ended 2 min in. We identified the bug in the code (a TakeUntil was left with a delay). 
The grating should be still possible to align since we have all parameters of the orientations and a pulse is sent on Digital Port 2 of the bonsai card at the start of each grating along with start and stop of SLAP2 imaging on DO0 and D01.
We confirmed in the file that those are present. 

Data is on /allen/scratch/OpenScope/Slap2/Data/794237/
