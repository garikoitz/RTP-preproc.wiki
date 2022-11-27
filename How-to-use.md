# How to use RTP-preproc


### Inputs
input folder should contain the following folders:
- *DIFF*
  - __Name__: *DIFF*
  - __Type__: *nifti*
  - __Description__: *Diffusion NIfTI image.*
  - __Notes__:*{}*

- *BVAL*
  - __Name__: *BVAL*
  - __Type__: *bval*
  - __Description__: *BVAL file.*
  - __Notes__:*{}*

- *BVEC*
  - __Name__: *BVEC*
  - __Type__: *bvec*
  - __Description__: *BVEC file.*
  - __Notes__:*{}*
  
------ optional ----------------
- *ANAT*
  - __Name__: *ANAT*
  - __Type__: *nifti*
  - __Description__: *Optional anatomical T1w NIfTI image. Required only if anatalign=true*
  - __Optional__:*true*
  - __Notes__:*{}*

- *FSMASK* 
  - __Name__: *FSMASK*
  - __Type__: *nifti*
  - __Description__: *Optional freesurfer mask, if not passed FSL will calculate it internally.*
  - __Optional__:*true*
  - __Notes__:*{}*

- *RDIF*
  - __Name__: *RDIF*
  - __Type__: *nifti*
  - __Description__: *Optional reverse phase encoded (rpe) diffusion NIfTI image.*
  - __Optional__:*true*
  - __Notes__:*{}*


- *RBVL*
  - __Name__: *RBVL*
  - __Type__: *bval*
  - __Description__: *Optional reverse phase encoded (rpe) BVAL file.*
  - __Optional__:*true*
  - __Notes__:*{}*


- *RBVC*
  - __Name__: *RBVC*
  - __Type__: *bvec*
  - __Description__: *Optional reverse phase encoded (rpe) BVEC file.*
  - __Optional__:*true*
  - __Notes__:*{}*


### Running
With the input organized in the correct way, running the preprocessing pipeline on Docker:
```
docker run --rm -ti \
    -v </path/to/input/>:/flywheel/v0/input/ \
    -v </path/for/output/>:/flywheel/v0/output \
    -v </path/for/example_config.json>:/flywheel/v0/config.json
    garikoitz/rtppreproc:<version-tag>
```

or Singularity:

```
singularity run -e --no-home \
    --bind /scratch:/scratch \
    --bind </path/to/input/>:/flywheel/v0/input/:ro \
    --bind </path/for/output/>:/flywheel/v0/output \
    --bind </path/for/example_config.json>:/flywheel/v0/config.json \
    rtppreproc_<version>.sif
```
