# Management script

Here's a shell script to manage the server with docker:

```sh
#! /bin/bash

localDir=~/teewords-server
containerName='teeworlds-server'
image='korriganmaster/rasp-teeworlds-server'

function help() {
	echo 'teeworlds-server accepts the folowing arguments:'
	echo "	start		: Start the server container and install the docker image if needed."
	echo "	stop		: Stop the server container."
	echo "	uninstall	: Uninstall the docker image and delete the server directory on the local system."
	return
}

function start() {
	if [ ! -d $localDir ]; then
		echo "Creating local server directory: $localDir"
		mkdir "$localDir"
	else
		echo "Local server directory: $localDir, already exists."
	fi

	containerInfos=($(getContainerInfos))
	if [ -z "$containerInfos" ]; then
		echo "Container $containerName does not exists, creating one..."
		docker run --name $containerName -d -p 8303:8303/udp -v $localDir:/teeworlds/datas $image
	elif [ "${containerInfos[2]}" == 'Up' ]; then
		echo "Container $containerName already running."
	else	
		echo "Container $containerName already exists, starting..."
		docker start $containerName
	fi
}

function stop() {
	containerInfos=($(getContainerInfos))
	if [ "${containerInfos[2]}" == 'Up' ]; then
		echo "Stopping container $containerName..."
		docker stop $containerName
	else
		echo "Container $containerName is not running."
	fi
}

function uninstall() {
	containerInfos=($(getContainerInfos))
	if [ -z "$containerInfos" ]; then
		echo "Container $containerName does not exists."
	else
		if [ "${containerInfos[2]}" == 'Up' ]; then
			echo "Container $containerName is running, stopping it..."
			docker stop $containerName
		fi

		echo "Removing container $containerName..."
		docker rm $containerName

		echo "Removing image $image..."
		docker rmi $image

		echo "Removing local directory $localDir..."
		rm -rf $localDir
	fi
}

function getContainerInfos() {
	infos=`docker ps -a --filter name=$containerName --format "{{.ID}};{{.Names}};{{.Status}}"`
	IFS=';'
	read -r -a infos <<< "$infos"

	echo "${infos[@]}"
}

if [ "$1" == '' ]; then
	echo 'Missing argument:'
	help
else 
	$1
fi
```
