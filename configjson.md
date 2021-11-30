# How to edit config.json

The config.json file controls everything the container will do.

**TODO**: Mengxing, can you sort them by the order of operation in the run file? it will be easier to explain the steps I guess...


## Fields
* **acqd:** acquisition phase encoding direction
* **denoise:** perform a principal component analysis (PCA) based denoising of the data (Veraart et al. 2016; Veraart, Fieremans, and Novikov 2016)
* **degibbs:** perform Gibbs ringing correction (Kellner et al. 2016)
* **eddy:** perform FSL's eddy current correction; if inverted phase encoding direction files are found, eddy will be done as part of FSL's topup (Andersson and Sotiropoulos 2016)
* **eddy_data_is_shelled:** do shell checks on diffusion data
* **eddy_slm/eddy_niter/eddy_repol/eddy_mpoder/eddy_slspec:** parameters pass to eddy
* **bias:** compute bias correction
* **bias_method:** bias correction method to apply if bias field is true; possible methods: ANTs (Tustison et al. 2010) and FSL (Smith, S. M et al. 2004)
* **antsb/antss/antsc:** parameters of initial mesh resolution/convergenceThreshold/shrink-factor for ANTs, when dwibiascorrect ants is called
* **topup_lambda:** replace lambda value in topup
* **ricn:** perform Rician background noise removal
* **norm:** perform intensity normalization
* **nval:** normalize the intensity of the FA white matter mask to this number
* **anatalign:** align dwi data with AC-PC anatomy
* **doreslice:** do reslicing to the amount set in reslice
* **reslice:** if doreslice, reslice the DWI data to an isotropic voxel of this value
* **saveoutput:** save all intermediate files for quality check or debugging
