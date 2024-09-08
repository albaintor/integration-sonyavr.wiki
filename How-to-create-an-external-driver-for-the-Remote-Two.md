# This guide will guide through the creation and configuration of an external driver running inside a container (eg through a NAS)

## Prerequisites
* Install docker desktop on your PC

## Creation of the Docker Image
This step is not necessary but makes things easier when you have multiple drivers to create and also it is configured to have generated config files on the same folder as the integration : if you recreate the docker you won't loose the config files
Otherwise the creation of the docker image has to be done only once and will be independent from the updates of the integration drivers

### Create the following file named `DockerFile`

For your information on how I created this file : go to [Docker hub](https://hub.docker.com/_/python) and search for python images, and chose Python image with Linux Alpine which is lightweight. You have to choose Python 3.11 as the Remote Two requires this version. I clicked on the following tag :
![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/38f3db42-c576-4f25-885b-742f1ffdc420)
Which points you to the DockerFile. This file has to be modified to (the 2 last lines) :
1. (Optional) Include the required modules : although it can be added later through the scripts but it will be faster to start the container while including the common modules in the image. Also for an unknown reason the modules from requirements.txt won't systematically be installed then you will have to add them to the command pip install <module 1> <module 2> ...
2. Modify the start command of the image : only one start command is possible in Docker, we don't want to run python directly but first install the additional modules, which depends on which driver are you going to install. We will use a shell script to launch the 2 commands (install modules then run the driver)

```dockerfile
#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "apply-templates.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#

FROM alpine:latest

# ensure local python is preferred over distribution python
ENV PATH /usr/local/bin:$PATH

# http://bugs.python.org/issue19846
# > At the moment, setting "LANG=C" on a Linux system *fundamentally breaks Python 3*, and that's not OK.
ENV LANG C.UTF-8

# runtime dependencies
RUN set -eux; \
	apk add --no-cache \
		ca-certificates \
		tzdata \
	;

ENV GPG_KEY A035C8C19219BA821ECEA86B64E628F8D684696D
ENV PYTHON_VERSION 3.11.9

RUN set -eux; \
	\
	apk add --no-cache --virtual .build-deps \
		gnupg \
		tar \
		xz \
		\
		bluez-dev \
		bzip2-dev \
		dpkg-dev dpkg \
		expat-dev \
		findutils \
		gcc \
		gdbm-dev \
		libc-dev \
		libffi-dev \
		libnsl-dev \
		libtirpc-dev \
		linux-headers \
		make \
		ncurses-dev \
		openssl-dev \
		pax-utils \
		readline-dev \
		sqlite-dev \
		tcl-dev \
		tk \
		tk-dev \
		util-linux-dev \
		xz-dev \
		zlib-dev \
	; \
	\
	wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; \
	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; \
	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; \
	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; \
	gpg --batch --verify python.tar.xz.asc python.tar.xz; \
	gpgconf --kill all; \
	rm -rf "$GNUPGHOME" python.tar.xz.asc; \
	mkdir -p /usr/src/python; \
	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; \
	rm python.tar.xz; \
	\
	cd /usr/src/python; \
	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; \
	./configure \
		--build="$gnuArch" \
		--enable-loadable-sqlite-extensions \
		--enable-optimizations \
		--enable-option-checking=fatal \
		--enable-shared \
		--with-lto \
		--with-system-expat \
		--without-ensurepip \
	; \
	nproc="$(nproc)"; \
# set thread stack size to 1MB so we don't segfault before we hit sys.getrecursionlimit()
# https://github.com/alpinelinux/aports/commit/2026e1259422d4e0cf92391ca2d3844356c649d0
	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; \
	LDFLAGS="${LDFLAGS:--Wl},--strip-all"; \
	make -j "$nproc" \
		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" \
		"LDFLAGS=${LDFLAGS:-}" \
		"PROFILE_TASK=${PROFILE_TASK:-}" \
	; \
# https://github.com/docker-library/python/issues/784
# prevent accidental usage of a system installed libpython of the same version
	rm python; \
	make -j "$nproc" \
		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" \
		"LDFLAGS=${LDFLAGS:--Wl},-rpath='\$\$ORIGIN/../lib'" \
		"PROFILE_TASK=${PROFILE_TASK:-}" \
		python \
	; \
	make install; \
	\
	cd /; \
	rm -rf /usr/src/python; \
	\
	find /usr/local -depth \
		\( \
			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) \
			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) \
		\) -exec rm -rf '{}' + \
	; \
	\
	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' \
		| tr ',' '\n' \
		| sort -u \
		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' \
		| xargs -rt apk add --no-network --virtual .python-rundeps \
	; \
	apk del --no-network .build-deps; \
	\
	python3 --version

# make some useful symlinks that are expected to exist ("/usr/local/bin/python" and friends)
RUN set -eux; \
	for src in idle3 pydoc3 python3 python3-config; do \
		dst="$(echo "$src" | tr -d 3)"; \
		[ -s "/usr/local/bin/$src" ]; \
		[ ! -e "/usr/local/bin/$dst" ]; \
		ln -svT "$src" "/usr/local/bin/$dst"; \
	done

# if this is called "PIP_VERSION", pip explodes with "ValueError: invalid truth value '<VERSION>'"
ENV PYTHON_PIP_VERSION 24.0
# https://github.com/docker-library/python/issues/365
ENV PYTHON_SETUPTOOLS_VERSION 65.5.1
# https://github.com/pypa/get-pip
ENV PYTHON_GET_PIP_URL https://github.com/pypa/get-pip/raw/dbf0c85f76fb6e1ab42aa672ffca6f0a675d9ee4/public/get-pip.py
ENV PYTHON_GET_PIP_SHA256 dfe9fd5c28dc98b5ac17979a953ea550cec37ae1b47a5116007395bfacff2ab9
ENV UC_CONFIG_HOME /data
ENV HOME /data

RUN set -eux; \
	\
	wget -O get-pip.py "$PYTHON_GET_PIP_URL"; \
	echo "$PYTHON_GET_PIP_SHA256 *get-pip.py" | sha256sum -c -; \
	\
	export PYTHONDONTWRITEBYTECODE=1; \
	\
	python get-pip.py \
		--disable-pip-version-check \
		--no-cache-dir \
		--no-compile \
		"pip==$PYTHON_PIP_VERSION" \
		"setuptools==$PYTHON_SETUPTOOLS_VERSION" \
	; \
	rm -f get-pip.py; \
	\
	pip --version

RUN pip install pyee>=12.0.0 ucapi==0.2.0 ssdp~=1.3.0 httpx~=0.27.0 requests~=2.31.0

CMD ["/data/run.sh"]
```
### Create the Docker image
Docker hub should be installed and run once
Launch a DOS command prompt, go where your Dockerfile is located then :
`docker build -t uc-python .`
This will take some time to download the packages and build the image...
You should see the new image in Docker Desktop :
![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/ee4a8e10-92b7-4975-a57e-fb95a0082c82)

## Export the Docker image to a file
The image has been created and added to docker desktop, now it has to be exported in an archive file in order to import it on your NAS or system which will be hosting the VMs

`docker save uc-python:latest -o ucpython`

You will get an archive file named `ucpython`

## Import the Docker image into your NAS
Copy the previous image file into your NAS
Launch your Container application (Container Manager for Synology, Container Station for QNAP, ...)

Import the image file : for the Synology, go to Image section, then Action > Import > Import from this DSM and select your image file.

You should see the imported image

## Prepare the drivers
The drivers will be stored on a NAS folder, accessible by the containers.
For example :
* docker
  * integration-sony
    * intg-sony
      * _driver files_
    * driver.json
    * run.sh
  * integration-orangetv
    * intg-orangetv
      * _driver files_
    * driver.json
    * run.sh
  * integration-zidoo
    * intg-zidoo
      * _driver files_
    * driver.json
    * run.sh

Each docker container will point to one of these subfolders (integration-sony, integration-orange-tv, integration-zidoo in this example)
For example :
`/docker/integration-sony -> /data in the container` for the Sony driver

Grab the drivers from github and unzip them in a dedicated subfolder as in the folder structure above
Then in each integration folder you will need to create a shell script named `run.sh` that will be executed by the container

```shell
#!/bin/sh
pip install --no-cache-dir -r /data/requirements.txt
cd /data
python /data/intg-sony/driver.py
```

Replace the last line by the name of the driver subfolder

Last thing : in some cases you will have to change folder permissions to be accessible by the container. Add everyone to permissions and tick apply to subfolders

![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/2aeab183-0c75-46a0-b4ba-bc26d2ae755d)


## Create the containers : one container per driver
Go to the container section and choose Create. The following describes the steps from a Synology NAS but it should be the same for the other systems

Select the impage `uc-python`, name it like 'uc-drivername` or whatever

![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/4d330432-8052-40da-acab-eed7cad00769)

Click next
![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/4bd6abe8-ce67-4ba0-9623-8ce374107e8d)
<img width="422" alt="image" src="https://github.com/albaintor/integration-sonyavr/assets/118518828/ca91eb47-c3e7-495a-a676-5b9576f72ca6">

* Select host mode instead of bridge mode (no need to configure port mapping between the host and the VM in that case)
* The port of the driver : it must match the port number from the driver.json file of the integration with e.g `"port": 8092` and change it so that it will be unique. You can change it in the json (and here) so that it will be unique if you have other external integrations
<img width="315" alt="image" src="https://github.com/albaintor/integration-sonyavr/assets/118518828/fe73922a-36ff-48e0-ab07-3edaa2032a19">

* If startup fails, it may be due to a duplicate port used, then increment it (in both container and json) until it starts (8093, 8095...)

I highly recommend to configure to configure your containers in HOST mode instead of BRIDGE mode, because :
* In host mode you can use device discovery
* On some drivers host mode is necessary (LG driver needs to send magic packets over the network to turn on TV and it won't work under bridge mode)

The other tricky part : we want to use driver files outside of the container, in order to easily update them without rebuilding the image.
So we define a mounting point like in the capture below:

![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/3edb14ef-7257-4a28-8b2a-4b2cd9a89f32)

Select the folder where are the files of your integration driver. And as internal mounting point, always choose /data. So all the files of your driver will be located in /data from the container point of view

Click next :

![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/80caaa31-0427-46b4-93c5-97e57bdb207d)

Click finish and start the container. Check after the logs if something is wrong, the container should remained started and running if everything goes fine

TIP : if the container won't start, for an unknown reason this may be due to the modules listed in requirements.txt not installed correctly although the script request them to start.
In that case, add the following line into the run.sh script before the python command :
`pip install module1 module2 ...`
where moduleN = each line in the requirements.txt file

## Register the new driver
Now the driver(s) are running, we can register them to the remote.

Normally drivers should be found through mDNS protocol by the remote but not if your container is configured in bridge mode

You can use Postman (easier) or curl to POST a request to the remote

### Driver file
In the driver folder, make a copy of `driver.json` file and name it `driver_ext.json`

Then edit it and add the following driver_url entry like in the example :  "driver_url": "ws://192.168.1.200:8094/ws"

=> The IP address will be the IP address of your NAS hosting the container

=> The port number will be the port number defined earlier for your driver

Example :
```json
{
  "driver_id": "uc_zidootv_driver",
  "driver_url": "ws://192.168.1.200:8094/ws",
  "version": "0.0.1",
  "min_core_api": "0.20.0",
...
}
```

### Register the driver

Replace the 1234 pin password by the active one on the remote, as well as the IP address by the **IP of your remote**

`curl -u web-configurator:1234 -X POST -H "Content-Type: application/json" -d @driver_ext.json http://192.168.1.100/api/intg/drivers`

Don't mix up with the IPs : this last one if the IP of your remote, whereas inside the driver_ext.json it is the IP of your NAS

Then you should see the new integration in your web configurator in the integration section. You can then start the setup workflow.

You can add as many external integrations as you want, here is my list : it consumes very little cpu and memory, so no worry about that
![image](https://github.com/albaintor/integration-sonyavr/assets/118518828/27052f40-3e21-43a1-b141-74e0d8c8d830)

