These are the options to install perSVade, which should be possible in any Linux, Mac or Windows OS (depending on the installation option). If you are running it in the BSC (internal use) you can skip this (see **Running in BSC clusters**).

### Option 1: Docker image

We created a docker image (see https://www.docker.com for installing docker) which can generate a container with perSVade installed. Once you have docker running in your computer you can install the image from https://hub.docker.com/r/mikischikora/persvade with:

`docker pull mikischikora/persvade:v1`

This will generate an image called `mikischikora/persvade:v1`, which you can see with `docker images`. By running this image (i.e. `docker run -i mikischikora/persvade:v1 <commands>`) you create a container (like a virtual machine inside your computer) that contains the content of this github repository (under `/perSVade/`, which is the working directory) and all the environment ready to use perSVade. For example, if you type `docker run -i mikischikora/persvade:v1 ls` you'll see how the container's working directory has the same structure as this github repository. Note that you can change the `v1` by any other available 'tag' that may be found in the dockerhub website.

As an example, the command below would output all the options of perSVade:

`docker run -i mikischikora/persvade:v1 scripts/perSVade.py --help`

NOTE: The image of perSVade takes around 19Gb of disk. This may be a problem if your docker writes files in a disk with low storage capacity (which can happen in some Linux systems). You can check this solution to solve it: https://stackoverflow.com/a/56126715. 

PROS: 

- Docker images can be run in any OS in a reproducible way.

CAVEATS: 

- Running docker requires root permissions, so that some users may have problems running perSVade with the docker image in the HPC clusters. 
- The sharing of data between the container and the host machine is not automatic, and you'll need to specify mounting points with (the -v option) for defining inputs of the pipeline and storing the outputs.
- You need to know a bit of docker to view the logs of the pipeline.

### Option 2: Singularity image

You can use singularity to run the docker image without root permissions (more info in https://sylabs.io/guides/3.2/user-guide/quick_start.html). Install singularity with:

`conda install -c conda-forge singularity`

Build a singularity image (stored in a file called `mikischikora_persvade_v1.sif`) obtained from Dockerhub (it is writable):

`singularity build ./mikischikora_persvade_v1.sif docker://mikischikora/persvade:v1`

Once the image file is created it can be moved to other direcories or systems (i.e. HPC clusters). You can use `singularity exec` to execute commands inside a container that has perSVade and it's dependencies installed in the path `/perSVade` of the container (with the same structure as this repository). For example, you can run a command to print the arguments of perSVade with:

`singularity exec -e mikischikora_persvade_v1.sif bash -c 'source /opt/conda/etc/profile.d/conda.sh && conda activate perSVade_env && python /perSVade/scripts/perSVade.py --help'`

Note that the `source /opt/conda/etc/profile.d/conda.sh && conda activate perSVade_env` is necessary to activate the environment in which `perSVade.py` runs.

You may also enter the container interactively with `singularity shell ./mikischikora_persvade_v1.sif` for testing purposes.

PROS:

- Singularity images can be run in any Linux or Mac OS in a reproducible way.
- The reading and writing of files into the actual filesystem of singularity is better than docker.
- Singularity images can be run on any Linux system without root permission.
- The singularity image is a file that can be transfered between machines.

CAVEATS: 

- Singularity images do not have optimal reproducibility in Windows systems.

### Option 3: Traditional installation

You can also install all the dependencies of perSVade on your own, which is a more tedious and error-prone process (as the process may not be reproducible across all machines). To do so, download the perSVade source code from one of the releases and decompress:

`wget https://github.com/Gabaldonlab/perSVade/archive/0.10.tar.gz`

`tar -xvf 0.10.tar.gz; rm 0.10.tar.gz`

This already contains all the scripts to run the pipeline. Note that the created file (for example `perSVade-v0.9`) will be referred as `<perSVade_dir>`. You should use the latest version.

perSVade is written in python, R and bash for Linux. Most of the dependecies can be installed through conda. It is advisable that you install these dependencies by creating a conda environment (for example called perSVade_env) with all of them (we reccommend using mamba, which is a faster alternative to conda), which we provide, with the following commands:

`cd <perSVade_dir>`

`conda install -y -c conda-forge mamba=0.15.3`

`mamba env create --file installation/perSVade_env.yml --name <env_name>`

`conda activate <env_name>`

In addition, you should install some additional dependencies and setup of other environments with the following command:

`./installation/setup_environment.sh`

We note that this script may not work in all machines. It is flexible to some extent, but there may be some system libraries incompatible with the dependencies. Make sure that this script ends with the message: `SUCCESS: all perSVade dependencies were properly installed.`

NOTE: This will create the following additional environments:

1. `<env_name>_bcftools_1.10.2_env`
2. `<env_name>_ete3_3.0.0_env`
3. `<env_name>_R_env`
4. `<env_name>_gridss_env`
5. `<env_name>_picard_env`
6. `<env_name>_AneuFinder_env`
7. `<env_name>_CONY_env`
8. `<env_name>_HMMcopy_env`
9. `<env_name>_RepeatMasker_env`

Make sure that none of them exist before running this script. You can change `<env_name>` to fullfil this requirement.

We note that this was tested with `conda 4.8.0` on a Linux-x86 64-bit architecture, installed at 03/2019. If you have a different conda version, you may change a bit the perSVade_env.yml file so that it does not create dependency problems.

As an example, the command below would output all the options of perSVade:

`conda activate <env_name> && ./scripts/perSVade.py --help`

PROS:

- You don't need to know singularity or docker

CAVEATS: 

- The installation may not be easy on your machine, since different conda versions may not be able to generate the perSVade_env. In addition, the installation of extra dependencies may be difficult.
- It won't work on Mac and windows.
- The reproducibility cannot be guaranteed 100%, since conda relies on system libraries that may be different across machines.