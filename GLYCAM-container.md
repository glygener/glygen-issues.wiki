This page explains how to setup and run the GLYCAM container to generate 3D images for glycans and glycoproteins.

## Prerequisites
The following software and tools need to be installed on your system:
- [BASH](https://en.wikipedia.org/wiki/Bash_(Unix_shell)). This is usually preinstalled in all Linux variants and
MacOS.
- [Git](https://git-scm.com/install/)
- [Docker Engine](https://docs.docker.com/engine/install/). Version: >=v28 is preferred so that docker compose is available. You can check the docker version with:
```Bash 
docker version
```
- Docker compose. Can be installed separately or comes with Docker Engine >=v28. You can test if its available with:
```Bash 
docker compose version
```

Ensure that your user has access to docker. This can be tested with the following command that will list all containers:
```Bash 
docker ps
```
If an error is shown that docker can not connect to the socket make sure the docker service is running with the following command (or contact your admin):
```Bash 
sudo systemctl start docker
```

If an error is shown that you do not have permission to use docker make sure that your user is added to the docker user group. This can be done with the following commands (or contact your admin):
```Bash 
sudo groupadd docker
sudo usermod -aG docker $USER
```
The first command might fail if the group already exists. It may also be required that you logout and login again to make these changes active.

## Install the GLYCAM container

- Clone the [GLYCAM delegator docker repository](https://github.com/GLYCAM-Web/GLYCAM_Delegator_Docker.git)
```
git clone https://github.com/GLYCAM-Web/GLYCAM_Delegator_Docker.git 
```
- Run the install command in the cloned repository folder:
```
cd GLYCAM_Delegator_Docker
./Install.bash
```

This can take several hours, require network connection and ~8.5GB of disc space. After the process is done check the log files in `logs` folder. The file `build_STDERR_<Date>.log` should only contain a single line that ends with `Built`.

## Preparing GLYCAM 3D structures generation
The container will generated multiple 3D structures in one process. It is important to note that all folders inside the `input-output/` folder of the GitHub folder will be mounted on the root level of the container. Input files should be added to the `inputs` folder of this folder and results will be found in the `outputs` folder. 
* By default the results are generated in a folder with the timestamp of execution. To reuse the same folder for multiple runs we need to overwrite this behavior with a fixed folder name. This is important to allow the container not to recreate PDB files that are already present from an earlier run. To use this optimization the container checks if in the current output folder a PDB file with `<GlyTouCan ID>.pdb` already exists. Edit the `SessionSettings.bash` in the top level of the GitHub folder and add the following line:
```
export OUT_SUBDIR="GlyGen"
```

## Generating GLYCAM glycan 3D structures
The input file is a two column CSV file with the GlyTouCan ID in the first column and the GLYCAM sequence in the second. The file is the same as provided in as [dataset 287](https://data.glygen.org/GLY_000287) in data.glygen.org.  

1. Copy the input file into the `inputs` folder of the `input-output/` GitHub folder.
2. Run the command to start the container and generate the 3D files. This command needs to run in the top level of the GitHub folder and contain the CSV file copied in 1.:
```
bash bin/run_command.bash Generate_Glycan_PDBs_From_Sequence_List /inputs/tiny.csv
```

This process will take several hours to run, depending on:
* number of sequences in the CSV file
* performance of the computer
* number of GlyTouCan IDs with existing IDs.

It is possible to parallelize the process and run multiple instances. Information for this can be found in the [GLYCAM GitHub documentation](https://github.com/GLYCAM-Web/GLYCAM_Delegator_Docker/blob/main/docs/Configuration.md).

For each line in the PDB file a STDOUT message with a timestamp will be generated. If this is run an a server it is possible to redirect the output and start the program as background process:
```
bash bin/run_command.bash Generate_Glycan_PDBs_From_Sequence_List /inputs/tiny.csv > out.txt 2> err.txt &
```

After the process is finished the last line in the output will show:
```
delegator_running-command exited with code 0
container is up
[+] Running 2/2
 ✔ Container delegator_running-command  Removed                                                                                                                                    
 ✔ Network glycam_delegator_docker_default   Removed     
```

The results will be found in `input-output/outputs/sequence/cb/GlyGen` of the GitHub folder:
```
├── logs
├── PDB
├── provenance
└── Generate_Glycan_PDBs_From_Sequence_List_DB.csv
```
The `logs` and `provenance` folders and their files are only relevant when reporting problems to GLYCAM. The `PDB` folder contains all PDB files with the file pattern `<GlyTouCan ID>.pdb`. The `Generate_Glycan_PDBs_From_Sequence_List_DB.csv` is the report of the generation. For each line in the input file is a corresponding line in this file:
* **#Basename**: GlyTouCan ID from the input file
* **Sequence_Provided**: GLYCAM sequence from the input file
* **Sequence_Processed**: GLYCAM sequence after processing by GLYCAM. Should be identical to the provided sequence.
* **sequence_id**: Sequence ID for the sequence assigned by the container.
* **pUUID**: Process ID assigned by the container. Will be used by GLYCAM team when debugging problems. 
* **conformerID**: Conformer used for the structure generation
* **Result**: Status of the 3D structure generation. "Finished normally" indicates a successful structure generation.
* **Date_time**: Time stamp of the structure generation
* **Note**: Additional notes if the generation failed

This file needs to be check and problems reported to the GLYCAM team and their repository:
* Any row with `Notes` column filled
* Any row with `Result` not marked as `Finished normally`



