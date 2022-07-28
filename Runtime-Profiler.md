This document aims to explain this branch's implementation (Runtime-Profiler). This container-based profiler captures system resource data within the container and the code base profile with TAU.

# Installataion and Usage

This step is needed to access the directory of the runtime-profiler.

`cd runtime-profiler`


Build the docker container in this example the container name is tagged as app-example:latest.

`docker build -t app-example:latest .`

To run profiler, specify container name and image name as arguments.

`sh profile.sh profiler app-example:latest`