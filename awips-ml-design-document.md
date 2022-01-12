# awips-ml Design Document
This document provides a high level overview of how awips-ml works internally. See diagram below for visual description of how it works. 

![](https://github.com/rmcsqrd/awips-ml/blob/main/aux/architecture.png)

## Container Overview
awips-ml is composed of three different docker containers described below. The quickstart and [awips-ml guide](https://github.com/rmcsqrd/awips-ml/wiki/awips-ml-guide) describe how to run the containers using `docker-compose`. The three containers are:
- __edexc__: This is a containerized [EDEX server](http://unidata.github.io/awips2/install/install-edex/). This container ingests data from an upstream [LDM](https://www.unidata.ucar.edu/software/ldm/). This container also is responsible for responding to requests from [CAVE](http://unidata.github.io/awips2/install/install-cave/). When new data is ingested from the upstream LDM, this container is responsible for transmitting the file via [pygcdm](https://github.com/rmcsqrd/pygcdm) to the `processc` container. Additionally, when transformed data is available in the `processc` container, the `edexc` container is responsible for receiving it via pygcdm.

- __processc__: This container is responsible for receiving new netCDF data from `edexc` via pygcdm, pre-processing it using custom user scripts, and sending the resulting numpy arrays via HTTP to the `tfc` container. When data (in the form of a numpy array) is returned via HTTP from the `tfc` container, the `processc` container is responsible for any user-defined post-processing before sending the resulting netCDF file via pygcdm to the `edexc` contianer.

- __tfc__: This container is responsible for hosting the machine learning model. It is based on the TensorFlow provided [docker image](https://www.tensorflow.org/tfx/serving/docker). It receives numpy arrays from `processc` and returns the model outputted numpy arrays to the `processc` container using HTTP in both cases. 

## Container Configuration
Several user specific customization options are included for awips-ml. There are two primary locations:
- `/usr/`: This folder has the most forward facing customization options that include pre/post-processing script locations and a location for user's to include their custom conda environment.yml file.
- `/edexc/etc/conf/`: This folder contains EDEX specific configuration files. Modification of these files will change what sort of data is ingested from the upstream LDM and how the data is displayed in CAVE. EDEX specific customization questions should be sent to the AWIPS team at support-awips@unidata.ucar.edu. 

Both locations and how to customize their contents are described in the [awips-ml usage guide](https://github.com/rmcsqrd/awips-ml/wiki/awips-ml-usage-guide#configuration). 

## Container Networking
This section describes how data is transferred between containers. Generally, awips-ml has two intra-container networking methods that need to be dealt with. The data transfer in/out of the `edexc` container is handled internally by the EDEX server. 

For intra-container networking, `docker-compose` launches a docker network called `pygcdm-net` for all network communication. The ports that the containers communicate via are defined in `/usr/config.yaml`. Note that all ports/hostnames defined in this file are defined as opposites. Generally this file does not need to be changed unless something precludes using the default ports. The only exception to this is:
- the `ml_model_location` field which specifies the ML model path. This is discussed in the usage guide.
- the `variable_spec` field which specifies the netCDF variable to transfer via pygcdm.

### `edexc` ⇄ `processc` networking
Data is transferred between `edexc` and `processc` using [pygcdm](https://github.com/rmcsqrd/pygcdm) which is based on [gCDM](https://github.com/Unidata/netcdf-java/tree/develop/gcdm) which is the Java implementation of gRPC for the Common Data Model (more of this is discussed in the README for pygcdm). At a high level, this allows netCDF data to be transferred more efficiently than via HTTP. 

pygcdm (and gCDM) is implemented such that the transaction is initiated by sending a request message to a server. The server then responds with a response message. As shown in the diagram above, `edexc` sends header/data requests to `processc` and receives header/data responses (and vice-versa).

Because response messages can only be sent in response to a request, this means that the `edexc` container needs a way of prompting `processc` to request data whenever new data is ingested from the LDM. To accomplish this, `edexc` sends a string containing the local file path of the newly ingested data (via [socket](https://docs.python.org/3/library/socket.html)). This message is received into an asynchronous queue in `processc`. When `processc` is ready, it pops the file path off the queue and uses this as part of it's request message to `edexc`. When `processc` has the transformed data from `tfc` it uses a similar process to prompt `edexc` to request the data for visualization via CAVE.

`edexc` starts the socket "trigger" process when new data is ingested from the LDM. When this data is ingested, it triggers an [`EXEC`](https://www.unidata.ucar.edu/software/ldm/ldm-current/basics/pqact.conf.html#EXEC) function (defined [here](https://github.com/rmcsqrd/awips-ml/blob/main/edexc/etc/conf/pqact.conf)) that calls a python trigger function (defined [here](https://github.com/rmcsqrd/awips-ml/blob/main/server/trigger.py)) that sends the file path via socket. Data being ingested into the EDEX is handled by a utility included with the EDEX install (located within the `edexc` container at `/awips2/ldm/dev/notifyAWIPS2-unidata.py`). 

The mechanism for the `processc` trigger process is more simple. It asynchronously waits to pop data from the trigger queue, requests the data, sends it to `tfc` then sends the file path of the transformed data back to `tfc` immediately. It doesn't rely on any existing internals like `edexc` does so is a more simple implementation.

### `processc` ⇄ `tfc` networking
The `processc` networking with `tfc` is much less complex than with `edexc`. It transfers numpy arrays via HTTP to a specified port on the `tfc` container and receives the ML model output via HTTP. 

## `/server/`
This folder is the "bread and butter" of awips-ml and is the location where the networking and processing code lives. When `docker-compose` starts the containers and docker network, it also starts these functions within the appropriate containers. There are three files in this folder which are discussed in this section.

### `container_servers.py`
This code is what allows `edexc` and `processc` to listen for and respond to data requests via pygcdm. The code contains a `BaseServer` task which implements the low level grpc and trigger functionality. `ProcessContainerServer` and `EDEXContainerServer` inherit from the `BaseServer` class and implement container specific functionality. 

Both classes read from the `usr/config.yaml` file when instantiated and use it's contents for deciding which ports to request/respond on etc. Networking is generally implemented using asynchronous python built-ins where possible to allow for `edexc` and `processc` to theoretically be deployed on different machines. 

### `grpc_api.py`
This code is a low-level wrapper around the pygcdm library. `container_servers.py` imports this code and uses it for making header/data requests and sending header/data responses. 

### `trigger.py`
This code is a small convenience function that is invoked by the `edexc` container to send a message containing the file path of the newly ingested data when a new file is ingested via EDEX. `processc` has this trigger functionality implemented in the `ProcessContainerServer` class. The reason it is broken out for `edexc` is because any trigger event occurs via the EDEX server calling the `EXEC` command (described previously) when a new file is ingested.