## Introduction

The pilot has the ability to execute the payload within a singularity/apptainer container using two different methods; using 1) ALRB or 2) raw singularity. Currently, ALRB is the preferred method in ATLAS, but it can be set in the Pilot default config file. Details can be found in the sections below.

## ALRB

The preferred container setup method in ATLAS is using ALRB;
```
atlasLocalSetup.sh -c <containter_path>
```

The pilot sets up the environmental variable <code>thePlatform</code>, expected by the setup script, but also added as the value for <code>container_path</code>. For user jobs, <code>thePlatform</code> is set to <code>job.alrbuserplatform</code> (extracted from platform/cmtconfig in the job definition, corresponding to the <code>$ALRB_USER_PLATFORM</code> value). If the job definition for a user job contains <code>--containerImage</code>, the corresponding value will be used as the <code>container_path</code> value, unless the ALRB user platform is defined. For production jobs, <code>thePlatform</code> is set to the cmtconfig/platform value from the job definition.

If container options are specified in queuedata, the pilot adds them as the value for the environmental variable <code>ALRB_CONT_CMDOPTS</code>.

### Example

In practice, to get around the piping problem (too many quote signs) the pilot is first writing the payload command to be executed within the container to a file, <code>container_script.sh</code>, and refers to it using the <code>ALRB_CONT_RUNPAYLOAD</code> environment variable which is known to the <code>atlasLocalSetup</code> script. A concrete example is given below.

```
export ATLAS_LOCAL_ROOT_BASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase;
export thePlatform="x86_64-slc6-gcc49-opt";
export ALRB_CONT_CMDOPTS="$ALRB_CONT_CMDOPTS -C";
export ALRB_CONT_RUNPAYLOAD='. /srv/container_script.sh';
source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh -c $thePlatform
```

## Raw singularity

For using direct/raw singularity, the pilot builds the command like so

```
cmd = "export workdir=" + workdir + "; singularity --verbose exec " + singularity_options + " " + image_path + \
                  " /bin/bash -c " + pipes.quote("cd $workdir;pwd;%s" % cmd)
```

where the <code>workdir</code> is the working directory, <code>singularity_options</code> is taken from the <code>container_options</code> field in queuedata (expected to contain -B, pilot always adds <code>/cvmfs,${workdir},/home</code>), and <code>image_name</code> is taken from the <code>--containerImage</code> value in the job definition.

## CRIC PanDA queue fields

| Field name        | Typical value                                   | Meaning                                              |
| ----------------- | ----------------------------------------------- | ---------------------------------------------------- |
| container_options | -B /cvmfs,/scratch,/etc/grid-security --contain | Option to be added to raw "singularity exec" command |
| container_type    | singularity:pilot | Container name and the name of the component that should set it up (pilot or wrapper). Pilot can handle strings like 'singularity:pilot;docker:wrapper'. If middleware is to be containerised, add 'container:middleware' (;-separated).|

## Pilot default config parameters

```
# Container parameters

[Container]

# Master parameter
# Is the pilot allowed to use containers? If False, then any database settings are ignored
allow_container: False

# Name of middleware image (to be revised)
# This image is used if middleware is not found locally on the worker node. Middleware is expected to be present
# in the container image
middleware_container: middleware.img

# The setup type can be either ALRB or (explicit) singularity
setup_type: ALRB
```
