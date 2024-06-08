- [Start the Docker container](#start-the-docker-container)
- [Generate the SSL Certificates](#generate-the-ssl-certificates)
- [Set up the smart contract](#set-up-the-smart-contract)

All the following steps have been tested with a machine equipped with a Linux (Ubuntu) operating system distribution. If you use another OS and face some issues, please do not hesitate to contact [edoardo.marangone@uniroma1.it](mailto:edoardo.marangone@uniroma1.it) for help. 

## Start the Docker container

### Install Docker
It all begins with the installation of Docker. Run
```terminal
edo@ubuntu-home:~$ curl -fsSL https://get.docker.com -o get-docker.sh
```
and then
```terminal
edo@ubuntu-home:~$ sudo sh get-docker.sh
```

(alternatively, you can use the APT sources as described on the [Docker website](https://docs.docker.com/engine/install/)). Then, 
run 
```terminal
edo@ubuntu-home:~$ sudo chmod 666 /var/run/docker.sock
```

### Download and run the CAKE container

Download the Docker Image for the Ethereum implementation of CAKE stored 
at the [Docker Hub](https://hub.docker.com/repository/docker/apwbs/cake/general) with the command 
```terminal
edo@ubuntu-home:~$ docker pull apwbs/cake:cake_ethereum
```

Clone this repo on your computer with 
```terminal
edo@ubuntu-home:~$ git clone https://github.com/apwbs/CAKE-demo.git
```
In the following, we will refer to the directory in which you cloned the project as `$PATH_TO_REPO_FOLDER`. At the end of the cloning, you should find a directory named `CAKE-demo` inside `$PATH_TO_REPO_FOLDER`.
After that, start one or more containers from the image previously downloaded. To do this, run 
```terminal
edo@ubuntu-home:~$ docker images
```
and copy the 'IMAGE ID' of the cake_ethereum image created at the previous step (e.g., `af66717e89cd`; we will refer to it as `$IMAGE_ID`). Then, 
run 
```terminal
edo@ubuntu-home:~$ docker run -it --name cake_ethereum_container --network host -v $PATH_TO_REPO_FOLDER/CAKE-demo/:/CAKE-demo $IMAGE_ID
```
to create a container starting from that image. At this stage, you should see a prompt in your terminal logged as `root` in the container instance.

Move to `CAKE-demo` from within your container instance, as from now on that is the environment from which we operate:
```terminal
edo@docker-container: cd CAKE-demo
```
#### A note about containers
To run the same first instance of a previously created container again, run `docker start cake_ethereum_container`, then run 
`docker attach cake_ethereum_container`. To run _other_ independent instances of the same container, run `docker exec -it cake_ethereum_container bash`. 
Running other instances (from the second on) of the same container with `docker start` and `docker attach` would not make them independent, with the undesirable effect that every command in one instance would also be applied in the other instances. Using `docker exec`, instead, you can open as many independent containers as you like.

## Generate the SSL Certificates
The purpose of this step is to generate the SSL certificates necessary for the communication between the different components of the system. 
From within the container (remember: inside the `CAKE-demo` sub-directory) create a new directory named `Keys` and move there:
```terminal
edo@docker-container:/CAKE-demo#:~$ mkdir Keys && cd Keys
```
 and run the following command to generate the keys for the **server**:
```terminal
edo@docker-container:/CAKE-demo#:~$ openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout server.key -out server.crt
```

Fill in the requested data on the terminal. For example:
```
Country Name (2 letter code) [AU]:IT
State or Province Name (full name) [Some-State]:IT
Locality Name (eg, city) []:Rome
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Sapienza
Organizational Unit Name (eg, section) []:Department of Computer Science
Common Name (e.g. server FQDN or YOUR name) []:DI-Sapienza
Email Address []:di@uniroma1.it
```
**Save the common name** somewhere (here, `DI-Sapienza`), as it will be requested [later](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations#set-the-environment)!

Then, run the following command to generate the keys for the **client**:
```terminal
edo@docker-container:/CAKE-demo#:~$ openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout client.key -out client.crt
```

and fill in the required data like before. For example:
```
Country Name (2 letter code) [AU]:IT
State or Province Name (full name) [Some-State]:IT
Locality Name (eg, city) []:Rome
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Uniroma1
Organizational Unit Name (eg, section) []:Department of CS
Common Name (e.g. server FQDN or YOUR name) []:CS-Uniroma1
Email Address []:cs@uniroma1.it
```

## Set up the smart contract
### Download and launch Ganache
[Download Ganache](https://archive.trufflesuite.com/ganache/) in a directory of your choice (from now on, `$GANACHE_DIR`). The downloaded file is an app-image executable (e.g., `ganache-2.7.1-linux-x86_64.AppImage`; we will refer to it as `$GANACHE_FILE`). Open a new _simple_ terminal (no need to be in a container here!) and run the following: 
```terminal
edo@ubuntu-home:~$ cd $GANACHE_DIR && chmod a+x $GANACHE_FILE
``` 
At this stage, we can launch Ganache:
```terminal
edo@ubuntu-home:/GANACHE_DIR#:~$ ./$GANACHE_FILE
```
A new Ganache instance should be running now. 

### Deploy the smart contract on Ganache

Create and start a new Ganache workspace through it (give it a name of your choice) and copy the IP of the RPC SERVER variable (you can see it in the top header of the window, e.g., `127.0.0.1` in `HTTP://127.0.0.1:7545`) in the `module.exports[networks][development][host]` configuration value of the `$PATH_TO_REPO_FOLDER/CAKE-demo/blockchain/truffle-config.js` file (line 100).

At this stage, the smart contract can be deployed onto the blockchain. To do so, enter the container instance you created before, navigate to the `CAKE-demo/blockchain` folder, run 
```terminal
edo@docker-container:/CAKE-demo/blockchain#:~$ truffle migrate --network development
```
and wait for the deployment of the contract on-chain.

Copy the contract address you can read among the output lines  \
(e.g., `> contract address: 0x00000000219ab540356cBB839Cbe05303d7705Fa`).

## All set!
Congratulations! You have just finished setting up the environment. Feel free to take a well-deserved moment of pride! Then, read next:
[Run CAKE locally](https://github.com/apwbs/CAKE-demo/wiki/Run-CAKE-locally).

