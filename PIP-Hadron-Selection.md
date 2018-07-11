# Contents 
1. [PIP and EventBuilder Cuts](#pip-and-eventbuilder-cuts)
2. [Comparison between PIP and EventBuilder Implementation](#comparison-between-pip-and-eventbuilder-implementation)
3. [Comparison between PIP and EventBuilder Timing Cuts](#comparison-between-pip-and-eventbuilder-timing-cuts)
4. 

# 1. PIP and EventBuilder Cuts 
This section covers the procedure used by PIP and EventBuilder in selecting hadron candidates from an event. The ordered cut list below illustrates the similarities and differences between the two. 

<table>
<tr><th>PIP Cuts </th><th>EventBuilder Cuts </th></tr>
<tr><td>

| Cut Name |
|--|
| Positive Charge Cut / Negative Charge                        |
| Beta Cut                                                     | 
| DC Fiducial Cuts for Positive / Negatively Charged Particles |
</td><td>

| Cut Name |
|--|
| Positive Charge Cut   |
| Timing Cut            |
</td></tr> </table>

# 2. Comparison between PIP and EventBuilder Implementation
After finding an electron candidate, on which the event start time is based, PIP and EventBuilder both identify hadrons using the cuts from the table above. The details on how the cuts are implemented are described in the next section.

### a. Timing Definition
The event start time is important in calculating #beta that is vital in identifying hadrons. The event start time is defined as the difference in recorded hit time in the FTOF and the time of flight of the trigger electron. Additional corrections to this time are added to account for variations in the RF timing and vertex timing correction. The corrected vertex time is the ration of the difference between the target's center and the trigger vertex position to the speed of light (it is assumed that the electron has a beta equal to one.) To account for the .... The exact definition is also used in PIP to set the event start time that is used to calculate hadronic time of flight information.

# 3. Comparison between PIP and EventBuilder Timing Cuts

### a. EventBuilder Timing Cuts
EventBuilder determines the hadron candidate ID by calculating the difference in measured TOF vs a given hypothesis TOF based on the particle type. It then takes the particle with the smallest delta t and assigns the candidate particle to the hypothesis particle ID. In effect it is a primitive maximum likelihood estimator. Below are plots that were made which required an electron candidate to be present in the event with a calculated start time. 

##### Proton Beta vs Momentum
![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/clas12pid/hadron_pid/h2_3049_pr_betap.png)

##### Kaon Plus Beta vs Momentum
![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/clas12pid/hadron_pid/h2_3049_kp_betap.png)

##### Pion Plus Beta vs Momentum
![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/clas12pid/hadron_pid/h2_3049_pp_betap.png)

Compared to the kaon plot which is constrained above and below, the proton beta vs momentum plot is only constrained above. This is because there are three possibilities for the hadron candidate to assume: proton, kaon, and pion. The final PID is assigned by comparing the measured time to the time by assuming a particular particle. This results in cases where the smallest time difference for the proton hypothesis returns everything that is equal in weight or heavier than the proton. If there was an additional particle in the selection process heavier than the proton, then the proton's beta vs momentum distribution would be constrained below and above the proton's mass.

In the pion plus plot there is a distinct cut off at approximately 3 GeV that manifest from vetoes from the Cherenkov detector. That is to say when a hadron candidate matches the kaon hypothesis but the track has a hit in the Low Threshold Cherenkov Counter (LTCC) below kaon threshold for Cherenkov production, EventBuilder reassigns the track as a pion. 

### b. PIP Timing Cuts (CLAS6 Approach)

### c. PIP Timing Cuts (New Approach)
PIP similarly uses timing information for hadron identification with the difference that it is statistically driven by using likelihood estimators and confidence intervals to assign IDs to hadron candidates.