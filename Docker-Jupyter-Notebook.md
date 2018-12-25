**docker pull continuumio/anaconda3** #Pull anaconda based docker image

**docker run -i -t continuumio/anaconda3 /bin/bash** #Create and run the docker container from the image and then access shell 

**docker run -i -t -p 8888:8888 continuumio/anaconda3 /bin/bash -c "/opt/conda/bin/conda install jupyter -y --quiet && mkdir /opt/notebooks && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='*' --port=8888 --no-browser --allow-root"** #Create and run the docker container from the image and then run jupyter notebook server

**docker start 5e84a08c1c28 && docker exec -d -t 5e84a08c1c28 /bin/bash -c "/opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='*' --port=8888 --no-browser --allow-root"** #Start the docker container and then run jupyter notebook server in detached mode

**docker run -i -t -p 8888:8888 continuumio/anaconda3 /bin/bash -c "useradd dev --create-home && mkdir /opt/notebooks && chown dev:dev /opt/notebooks && su - dev -c \"/opt/conda/bin/conda install jupyter -y --quiet && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='*' --port=8888 --no-browser\""** ##Create and run the docker container from the image and then run jupyter notebook server as user dev

**docker run -i -t -v /Users/dev/analyze:/opt/notebooks  -p 8888:8888 continuumio/anaconda3 /bin/bash -c "/opt/conda/bin/conda install jupyter -y --quiet && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --ip='*' --port=8888 --no-browser --allow-root"** #Create and run the docker container from the image and then run jupyter notebook server mapped to /Users/dev/analyze on host machine
