
You can run the perSVade pipeline with:

- If you used the Docker installation:

    `docker run -v <full_path_to_reference_genome>:/reference_genome_dir -v <full_path_to_output_directory>:/output_directory -v <full_path_to_readsDir>:/reads  mikischikora/persvade:v1 python -u ./scripts/perSVade.py -r /output_directory/reference_genome.fasta -o /output_directory -p <ploidy, 1 or 2> -f1 /reads/reads1.fastq.gz -f2 /reads/reads2.fastq.gz`

    Note that `<full_path_to_reference_genome>`, `<full_path_to_output_directory>` and `<full_path_to_readsDir>` should be the full paths to the directories in the host machine that contain the reference genome (called reference_genome.fasta), the desired output directory of perSVade and the raw reads (called reads1.fastq.gz and reads2.fastq.gz). Note that the arguments -r, -o, -r1 and -r2 of perSVade refer to paths inside the container, and the -v commmands define mounting points between the container and the host machine. These mounting points are thus essential to allow the input of files to perSVade and the persistence of the data generated. 

    Note that the docker container runs the commands with the `perSVade_env` activated.

- If you used the Singularity installation:

	`singularity exec -e ./mikischikora_persvade_v1.sif bash -c 'source /opt/conda/etc/profile.d/conda.sh && conda activate perSVade_env && python /perSVade/scripts/perSVade.py -r <path to the reference genome (fasta)> -o <output_directory> -p <ploidy, 1 or 2> -f1 <forward_reads.fastq.gz> -f2 <reverse_reads.fastq.gz>'`

	NOTE: Here the `<path to the reference genome (fasta)>`, `<output_directory>`, `<forward_reads.fastq.gz>` and `<reverse_reads.fastq.gz>` are the actual files in the host machine. 

- If you used the traditional installation:

	`conda activate perSVade_env`

	`python ./scripts/perSVade.py -r <path to the reference genome (fasta)> -o <output_directory> -p <ploidy, 1 or 2> -f1 <forward_reads.fastq.gz> -f2 <reverse_reads.fastq.gz>`


By default, perSVade runs SV calling optimised on random simulations, read depth-based CNV calling with AneuFinder/HMMcopy and integration of SVs and CNVs into a single vcf.

However, this is a flexible pipeline with several options. Type `./scripts/perSVade.py -h` to understand what is the meaning of these options. Note that there are some of them which are flagged as "ONLY TO BE USED FOR DEVELOPMENT. USE AT YOUR OWN RISK!". These are arguments that are useful for developing the pipeline, but are not intended for most users.

In addition, you can import the file `./scripts/sv_functions.py` as a python module, which is useful to run some specific functions from a python script/shell. This module can be loaded with these python commands:

`import sys; sys.path.append("./scripts")`

`import sv_functions as fun`

You can run a python script inside the Docker container that imports `sv_functions`, by using the -v option of `docker run` to share data between the host machine and the container (see above for more detailed examples on how to use the -v option). 

Regarding running this in singularity, you can create a script that imports the functions from `/perSVade/scripts/sv_functions.py` and run it with `singularity exec`. Singularity has access to all the host machine files, so that you don't need to specify mounting points as with the docker image.