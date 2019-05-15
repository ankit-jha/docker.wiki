### Docker Image with custom memory and swap size
`docker build -m 3g --memory-swap -1 -f MyDockerfile .`

### Pull anaconda based docker image
`docker pull continuumio/anaconda3`

### Create and run the docker container from the image and then run jupyter notebook server
`docker run -i -t -p 8888:8888 continuumio/anaconda3 /bin/bash -c "/opt/conda/bin/conda install jupyter -y --quiet && mkdir -p /opt/notebooks && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='0.0.0.0' --port=8888 --no-browser --allow-root"`

### Create and run the docker container from the image and then run jupyter notebook server as user dev
`docker run -i -t -p 8888:8888 continuumio/anaconda3 /bin/bash -c "useradd dev --create-home && mkdir -p /opt/notebooks && chown dev:dev /opt/notebooks && su - dev -c \"/opt/conda/bin/conda install jupyter -y --quiet && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='0.0.0.0' --port=8888 --no-browser\""`

### Create and run the docker container named jupyter from the image and then run jupyter notebook server mapped to /Users/dev/analyze on host machine
`docker run --name jupyter -i -t -v /Users/dev/analyze:/opt/notebooks  -p 8888:8888 continuumio/anaconda3 /bin/bash -c "/opt/conda/bin/conda install jupyter -y --quiet && mkdir -p /opt/notebooks && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='0.0.0.0' --port=8888 --no-browser --allow-root"`

### Get token for login from container named py3
`docker exec py3 bash -c "jupyter notebook list"`

### Add R kernel
[R with Conda](https://docs.anaconda.com/anaconda/user-guide/tasks/use-r-language/)
``` 
conda update conda
conda install -c r r-base
conda install -c r r-essentials
```
### Install devtools 
`conda install -c r r-devtools`

### Install rword2vec via devtools
```
$ docker exec -it jupyter bash 
/# R 
> library(devtools)
> devtools::install_github("mukul13/rword2vec") 
```
Dev Tools Installation issues

https://github.com/r-lib/devtools/issues/1722#issuecomment-370019534

https://github.com/conda-forge/r-devtools-feedstock/issues/4