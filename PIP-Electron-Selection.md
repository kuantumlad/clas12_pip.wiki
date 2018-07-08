# Contents

1. [Particle ID Package (PIP) and EventBuilder Cuts](#pip-and-eventbuilder-cuts)
2. [Comparison between PIP and EventBuilder Implementation](#comparison-between-pip-and-eventbuilder-implementation)
3. [Comparison between PIP and EventBuilder Fiducial Region Cuts](#comparison-between-pip-and-eventbuilder-fiducial-region-cuts)
4. [Comparison between PIP and EventBuilder Sampling Fraction Cuts](#comparison-between-pip-and-eventbuilder-sampling-fraction-cuts)
5. [Comparison between PIP and EventBuilder Minimum Momentum Cuts](#comparison-between-pip-and-eventbuilder-minimum-momentum-cuts)
6. [Comparison between PIP and EventBuilder Vertex Cuts](#comparison-between-pip-and-eventbuilder-vertex-cuts)
7. [Cut Discrimination Power](#cut-discrimination-power)

## PIP and EventBuilder Cuts 
This section covers the procedure used in selecting an electron candidate from the event. The following list represents the order of the cuts applied: 

<table>
<tr><th>PIP Cuts </th><th>EventBuilder Cuts </th></tr>
<tr><td>

| Cut Name |
|--|
| Negative Charge              |
| DC Region 1 Fiducial Cut     | 
| DC Region 2 Fiducial Cut     |
| DC Region 3 Fiducial Cut     |
| PCAL Fiducial Cut            |
| Sampling Fraction Cut        |
| FTOF Hit Response            | 
| HTCC Nphe Cut                |
| Minimum Momentum Cut         |
| PCAL Energy Deposited Cut    |
| Vertex Cut                   |

</td><td>

| Cut Name |
|--|
| Negative Charge Cut       |
| Sampling Fraction Cut     |
| HTCC Nphe Cut             |
| FTOF Hit Response         |
| PCAL Energy Deposited Cut |
</td></tr> </table>


***

***

## Comparison between PIP and EventBuilder Implementation
The following briefly outlines what is carried out in both EventBuilder and PIP to assign a particle an electron 'tag'.
### a. EventBuilder Electron Selection

#### i. Track Assignment 
Charged particles are mapped to tracks based on geometrical matching which takes multiple detector responses and compares it with a predicted trajectory. The difference between these two points, the detector hit and predicted track hit, is known as Distance of Closest Approach (DOCA). Detector responses, typically hit based information, which fall within a loose and flat detector dependent cut range of 15-20 cm for the DOCA are qualified for a particle track. The tracks are organized with tracks with those from the Forward Detector first, the Central Detector second, and lastly those "tracks" from the Forward Tagger. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/structure/recparticlearray_sort.png)

After a track is found it must be associated to a particle type, which is discussed next. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/recon_doca/clas12_recon_doca_ftof1b.png "FTOF1B DOCA")

#### ii. Assigning an ID to a particle track
EventBuilder takes the tracks after reconstruction and assigns a tag to each track, or a particle ID. However, an event must have a trigger electron present, and if not then another particle must be found for triggering on. The trigger particle is assigned to a track that meets each of the requirements under the 'EventBuilder Cuts' table _in addition_ to a response in the FTOF ( preferential to layer 1B with better timing resolution ). If the track does not meet the above criteria, the track with the highest energy and a hit in the FTOF is assumed to be a pion. This trigger track is thus assigned as an electron or pion, and placed into the 0<sup>th</sup> index of the "REC::Particle" bank. Any other tracks with a momentum less than the trigger electron but also passes the cuts in EventBuilder Table are tagged with an electron id, similarly for anti-electrons. Therefore, all tracks that are labeled as an (anti)electron must pass the specified EventBuilder cuts, and ones with the highest momentum in the event are also taken to create an event start time/used as the trigger particle.


### b. PIP Electron Selection 
A similar approach to EventBuilder is taken in the PIP framework. Particle ID Package (PIP) is a wrapper on top of EventBuilder which provides users with the ability to apply additional cuts for improved particle id. The `ElectronPID` class loops over all the REC::Particle bank tracks and assigns a boolean whether or not the track passed all the specified cuts in the PIP Cut table. It then returns the highest energy track among all electron candidates within the event. The return items is a Java object that with the key as a boolean, and the value as the index of the electron candidate within REC::Particle Bank. 

### Comparison between PIP and EventBuilder Fiducial Region Cuts

EventBuilder in its current stage does not implement fiducial cuts, whereas PIP does. The fiducial regions that PIP accounts for include DC regions 1 through 3, and PCAL edges. Tracks outside a local fiducial region are poorly reconstructed and in the case of the PCAL may not correctly represent the energy of the track. To remove these regions PIP draws from a database containing tight, nominal, and loose values which allows for easy of use during systematic error studies which rely heavily on altering the cut boundaries. In its current form the cut boundaries where taken by eye where there was a noticeable drop is rates across the local hit region. It is critical to implement these cuts first as many other variables may poorly represent the data. For example the sampling fraction plots will contain poorly reconstructed tracks at the higher momentum range resulting in poor sampling fraction fits and thus poorly defined momentum and sector dependent sampling fraction cuts.

The 2D histograms below present fiducial cuts (red lines) implemented for each detector volume in the order they occur within the code.  

### a. Drift Chamber Fiducial Cut
DC Fiducial Cuts for all charged tracks. The hit position of a track is displayed in the coordinate system of the hall. Hit positions within each detector volume are determined by using the REC::Traj banks x and y variables at each super layer of the drift chambers as determined by reconstruction. Sector based information is provided in the REC::Track bank. The cut boundary, denoted by the red line, is shown for the drift chamber in region 2 in the following plot for all negative tracks before cuts (left), after fiducial cut (middle), and with all the sectors rotated together (right). Here the data is taken from an in-bending run, meaning the electron's trajectory is closer to the beam line, whereas for an out-bending run the negative tracks would hit toward the middle of the drift chambers. The degree of this depends on the magnetic field strength. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h2_el_dchit_R2_traj_cuts.png)


### b. PCAL Fiducial Cut
Creating the boundary for this cut first requires finding a pseudo electron candidate; pseudo in the sense that a plausible electron must be identified from a handful of cuts before determining the cut region. This reasons for this is each of the negatively charged particles have a unique fiducial region that is dependent on how they interact with the calorimeter detector volume. Another way of deterring the fiducial region of the PCAL is by mapping out the value of a track's sampling fraction over the surface of the detector. Thereby this allows one to see how far in from the edge of the detector the shower created by incident tracks are properly reported. A link is provided to look at at the readers discretion [here](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_all_sector_pcal_sfxy.pdf)

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_all_sector_pcal_sfxy.png)

A zoomed in version of the cut region is presented here also for one sector with the first four cuts implemented to find a pseudo-electron candidate. 
![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h2_3049_el_pcalhitxy_cutlvl4_final.png)

## Comparison between PIP and EventBuilder Sampling Fraction Cuts 
Below are plots featuring results from both PIP and EventBuilder for the electron candidate for a given sector from _run 4031_. Electron candidates from EventBuilder, which preferentially takes the primary electron track and places in the first element of "REC::Particle", are plotted by choosing only tracks with index 0 and PID == 11. This cut is crucial for separating negative pions from electron candidates in the final sample of electron candidates. It is also effective because the two particle types have distinct sampling fraction signatures in the calorimeters. 

### a.EventBuilder SF Results:
Below is an example of the sampling fraction per sector with the EventBuilder sampling fraction cut overlaid on each. The fit was produced by fitting a momentum dependent function of the form to the sampling fraction integrated over all sectors.  are of candidate particles that are in the zeroth index of the REC::Particle bank with a defined PID of 11. 
![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/clas12pid/Slide1.png)

### b. PIP SF Result:

Whereas in PIP the electron candidate sampling fraction cut is implemented based on subset of the data from the a specified run. Calculating the constants for a defined fit to the sampling fraction is not a straight forward procedure. Firstly, at high momentum the sampling fraction is weighted downward due to the deposited energy not being fully contained within the detector volume. To extract the fit parameters the SF was sliced in momentum bins, and at larger momentum a gaussian fit to the SF resulted in poor estimation of the mean because the deposited energy was not fully reconstructed. By implementing fiducial cuts first this issue was then resolved. 
The difference between the run/sector dependent cuts that were implemented in PIP (left) versus EventBuilder (right) is provided below. It is important to note that EventBuilder cuts on the SF v.s. Total Energy deposited rather than SF v.s. momentum of the track. The functional form of the sampling fraction fits used in PIP to fit the mean and the sigmas provided by the fits are as follows

<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_0&space;&plus;&space;\frac{\mu_1}{\sqrt{p-0.1}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_0&space;&plus;&space;\frac{\mu_1}{\sqrt{p-0.1}}" title="\mu_0 + \frac{\mu_1}{\sqrt{p-0.1}}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma_0&space;&plus;&space;\frac{\sigma_1}{\sqrt{p-0.1}}&space;&plus;&space;\frac{\sigma_2}{p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma_0&space;&plus;&space;\frac{\sigma_1}{\sqrt{p-0.1}}&space;&plus;&space;\frac{\sigma_2}{p}" title="\sigma_0 + \frac{\sigma_1}{\sqrt{p-0.1}} + \frac{\sigma_2}{p}" /></a>

The first coefficient in the sigma fit is due to leakage within a PMT and PMT to PMT calibrations, the second is a result of statistical fluctuation, and the third is a result of the noise introduced to the PMT's signal. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_4013_el_sector_ectotp_comp.png)

## Comparison between PIP and EventBuilder Minimum Momentum Cuts
Low momentum electron candidates are removed by requiring their momentum to be greater than 1.5 GeV for this particular run. This value is scaled down to 1.0 GeV and 0.5 GeV for runs with beam energy of 6.4 GeV and 2.2 GeV respectively. The red line shows where the cut is made. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_4013_thetap_comp.png)

## Comparison between PIP and EventBuilder Vertex Cuts
A sector dependent vertex cut is implements to ensure that the electron candidates are from the target cell as opposed to the foil downstream or tracks that were poorly reconstructed back to the origin, or target cell. The reason for sector dependent cuts is that the measured magnetic field map in the hall will, if measured poorly, will result in the measured target position being slightly shifted as clearly seen in the below figure. Note the straight red lines represent the maximum limit across all sectors for the cut. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_4013_el_phivz_comp.png)

## Cut Discrimination Power
Measuring the strength of each cut used to determine an electron candidate was done by taking fraction of the total number that passed the Nth cut to the total number of negative tracks. In this way it is possible to determine how many negative tracks passed each cut independent of other cuts. For example out of all negative tracks, 84.29 % passed the DC R1 Fiducial cut. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/cut_discr_4013.png)

## Final PIP Electron Sample
On the other hand to see the stacked effect of multiple cuts being applied in a specific order a funnel plot was created to visually see the impact of each cut at various cut levels. The total number of negative tracks that the analysis starts with is at the top, and the total number of final electron candidates is at the very bottom.

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/cut_rates_4013.png)


### a. Final PIP Kinematic Sample 
Lastly the final sample of electron candidates as determined by PIP versus EventBuilder for three kinematic variables: momentum, theta, and phi, are plotted for comparison. 

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_comp_el_pid.png)

The final invariant mass spectrum produced by PIP.

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_4013_w_bc.png)

The final exclusive variables such as Q2 and Bjorken x is plotted below with all final electron candidate particles from PIP (left) and EventBuilder (right) without any additional cuts.

![alt text](https://userweb.jlab.org/~bclary/gitwiki_pics/pippid/h_4013_comp_q2x.png)