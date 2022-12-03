# How to edit config.json

The config.json file controls everything the container will do.

## Fields
* **acqd:** acquisition phase encoding direction; _default: AP_
* **denoise:** perform a principal component analysis (PCA) based denoising of the data (Veraart et al. 2016; Veraart, Fieremans, and Novikov 2016); _default: true_
* **degibbs:** perform Gibbs ringing correction (Kellner et al. 2016); _default:true_
* **eddy:** perform FSL's eddy current correction; if inverted phase encoding direction files are found, eddy will be done as part of FSL's topup (Andersson and Sotiropoulos 2016); _default: true_
* **eddy_data_is_shelled:** do shell checks on diffusion data; _default: true_
* **eddy_slm/eddy_niter/eddy_repol/eddy_mpoder/eddy_slspec:** parameters pass to eddy; default: linear/5/true/0/""/
* **bias:** compute bias correction; _default: true_
* **bias_method:** bias correction method to apply if bias field is true; possible methods: ANTs (Tustison et al. 2010) and FSL (Smith, S. M et al. 2004); _default: ants_
* **antsb/antss/antsc:** parameters of initial mesh resolution/convergenceThreshold/shrink-factor for ANTs, when dwibiascorrect ants is called; _default: [150,3]/[200x200,1e-6]/2_
* **topup_lambda:** replace lambda value in topup; _default: "0.005,0.001,0.0001,0.000015,0.000005,0.0000005,0.00000005,0.0000000005,0.00000000001"_
* **ricn:** perform Rician background noise removal; _default: true_
* **norm:** perform intensity normalization; _default: false_
* **nval:** normalize the intensity of the FA white matter mask to this number; _default: 1000_
* **anatalign:** align dwi data with AC-PC anatomy; _default: true_
* **doreslice:** do reslicing to the amount set in reslice; _default: false_
* **reslice:** if doreslice, reslice the DWI data to an isotropic voxel of this value; _default: 1_
* **saveoutput:** save all intermediate files for quality check or debugging; _default: true_

