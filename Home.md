Welcome to the baumNetCoupling wiki! This page will walk you through the necessary steps for replicating results from Baum et al., "Development of structure-function coupling in human brain networks during youth."

# 1.) SAMPLE CONSTRUCTION

`cs_sample_construction.R`
`longitudinal_sample_construction.R`

First, these scripts will define cross-sectional (cs) and longitudinal study samples after applying the following exclusion criteria:

* ltnExcludev2 == 0
* t1Exclude == 0
* nbackFcExclude == 0
* restExclude == 0
* dti64Exclude == 0
* dti64ProtocolValidationStatusExclude == 0
* b0ProtocolValidationStatus == 1

These scripts also aggregate the structural and functional connectivity data for each participant.  Additional participants were excluded if they had any fully disconnected nodes in structural or functional brain networks.  Brain network data is vectorized and exported for analysis in Matlab.

**Cross-sectional sample construction:**

Neuroimaging and behavioral data were obtained from 1,601 youth who participated in the Philadelphia Neurodevelopmental Cohort (PNC), a large community-based study of brain development (Satterthwaite et al., 2014). From this original sample, 340 participants were excluded based on health criteria, including psychoactive medication use at the time of study, medical problems that could impact brain function, a history of psychiatric hospitalization, and gross structural brain abnormalities. Of the remaining 1,261 participants, 45 were excluded for poor T1-weighted image quality, which assessed with both manual and automated quality assurance procedures. Of the remaining 1,216 participants, 267 were excluded for poor quality or missing n-back functional connectivity data. From the remaining sample, 149 participants were excluded for poor quality or missing resting-state functional connectivity data, and 160 were then removed for poor quality or missing diffusion-weighted imaging data. After these exclusions, 740 participants remained in the study sample. Lastly, 3 participants were excluded due to poor atlas coverage in native diffusion space, and 10 more participants were excluded for having fully disconnected nodes in structural brain networks. In sum, following rigorous quality assurance procedures for structural imaging, diffusion imaging, n-back task fMRI, and resting-state fMRI, we retained 727 participants in the study sample between the ages of 8 and 23 years old (mean= 15.9 years, s.d. = 3.2, 420 females).


# 2.) CALCULATE NETWORK METRICS
`cs_network_metrics.m`
`longitudinal_network_metrics.m`

These matlab scripts generate the main measures of interest in this study, and apply consistency-based thresholding for structural connectivity matrices (Roberts et al., NeuroImage 2017).  The following brain network metrics are calculated with this script:

* Regional structure-function coupling
* Participation coefficient
* Node strength
* Modularity (_Q_)

Regional structure-function coupling values were averaged across participants and projected onto the cortical surface, as shown in **Figure 2A**.

# 3.) GROUP-LEVEL ANALYSIS
`cs_coupling_group_analysis.R`
`longitudinal_coupling_group_analysis.R`

These R scripts read in the demographic and brain network data generated in steps 1 and 2, and run group-level statistical analyses.  These scripts perform the following:

* Run GAMs estimating age effects on regional structure-function coupling
* Evaluate relationship between coupling and other cortical properties

`cs_coupling_group_analysis.R` generates results and plots for **Figures 2, 3, and 5**

`longitudinal_coupling_group_analysis.R` generates results for **Figure 4**