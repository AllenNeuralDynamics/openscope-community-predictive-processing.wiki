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
C57 wild type
Injected with ASAP8 voltage indicator on January 29 2025 
HPC injection  AAV 29.9 at 12:37 AM

Started with mice at about 9:30
Experiment done with Maedeh, Carter, Jerome. 

Water leakage occurred initially that caused delays in imaging. 
Andrew fixed it with Kwik Seal

Bonsai workflow set for 15min long. 
Paremeters fed to Bonsai: 
* Baseline 480
* Mismatch 4
* Receptive field 6

Real Imaging started at about 10:45

We are imaging with SLAP2. 2 planes chosen 
Layers 2/3 cell. We are approximately in V1, this is not precisely targeted in this experiment. 
- on soma and proximal dendrites 
- Dendrites in upper layers. 

Planes are chosen by eye. 

Signal is not very strong but we do see somas and dendrites. 
Maedeh acquired reference stacks for online motion correction. 

Started experiment at 11:47
We noticed light leak onto the data. this was expected given the set-up (we did not optimize it for this test). 

Laser cooling is oscillating the fan, probably related to some feedback weight that need to be optimized. 


Ran went successfully. 
Experimented ended at 12:10.

Data is on /allen/scratch/OpenScope/Slap2/Data/787727/
