- [Docker container](#docker-container)
- [Generate SSL Certificates](#generate-ssl-certificates)
- [Contracts deployment](#contracts-deployment)
- [Set environment](#set-environment)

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

## Set the environment
After deploying the contract, create a file named `.env` in the `CAKE-demo/src` folder.
To do so, move to the `CAKE-demo/src` directory, then create and open a new file with a text editor as follows:
```terminal
edo@docker-container:/CAKE-demo/src#:~$ nano .env
```
(the container comes endowed with `nano`, but feel free to install alternative IDEs of your choice).
Below, you can find a default example of which entries the file must contain:
```python
# Smart Contract Address
SMART_CONTRACT_CAKE_ETH="<smart_contract_address>"

# Environment variables
HEADER=64
SDM_PORT=5050
SKM_PORT=5051
SERVER_SNI_HOSTNAME="<common_name>"

# Fill in the following addresses and keys
ADDRESS_SKM="<address1>"
PRIVATEKEY_SKM="<key1>"
ADDRESS_SDM="<address2>"
PRIVATEKEY_SDM="<key2>"
ADDRESS_CERTIFIER="<address3>"
PRIVATEKEY_CERTIFIER="<key3>"

# Add addresses and private keys of the actors involved in your run below (change the actor names, if need be)
ADDRESS_ECONOMICOPERATOR="<address4>"
PRIVATEKEY_ECONOMICOPERATOR="<key4>"
ADDRESS_CUSTOMS="<address5>"
PRIVATEKEY_CUSTOMS="<key5>"
ADDRESS_COURIER="<address6>"
PRIVATEKEY_COURIER="<key6>"
```
First of all, associate the blockchain address of the smart contract deployed in the previous step.
After that line, associate private keys and addresses to the core components of CAKE and its actors (please find more information about their functionalities on the [CAKE paper](https://doi.org/10.48550/arXiv.2207.08484)). 
**Notice** that the private keys are _not_ supposed to be stored in a file in-clear in production environments. We do so in this demo for the sake of simplicity.

You can find pre-built addresses and private keys among the default accounts generated within the Ganache workspace (move the focus to the Ganache workspace again to take inspiration: addresses are in clear while the associated private keys can be found by clicking on the key icons to the right).

After filling in all the values, the file should look like this:
```python
# Smart Contract Address
SMART_CONTRACT_CAKE_ETH="0x00000000219ab540356cBB839Cbe05303d7705Fa"

# Environment variables
HEADER=64
SDM_PORT=5050
SKM_PORT=5051
SERVER_SNI_HOSTNAME="DI-Sapienza"

# Addresses and keys
ADDRESS_SKM="0xB963A1af104E68c7dB1F89375f5c7649dfAdb79b"
PRIVATEKEY_SKM="0xe8b5994cb778e6b97dff05385186aeb1ba3b28f0b02753ddf719db0164e3e230"
ADDRESS_SDM="0x25ED0B569ea5295462Ed63440eaA887aF5073C58"
PRIVATEKEY_SDM="0x487d4b6457d2dfdda492b03a5ecf23bacb14f781872a32dc4a1caf2279096853"
ADDRESS_CERTIFIER="0x878E04B38980c46C1F56cb4e8081E353780dAD59"
PRIVATEKEY_CERTIFIER="0x6c9ad165532b8c1492beee89cb4a91df64e73195370414628ed426c040638487"

# Addresses and private keys of the actors involved in your run below (change the actor names, if need be)
ADDRESS_ECONOMICOPERATOR="0xB287c064C30B201373AC8dCCB48fEA9B8434f10e"
PRIVATEKEY_ECONOMICOPERATOR="0xc283927c96852cae3011bcc9d1295aa6848e2653574bd6e829fbc3f7b5034154"
ADDRESS_CUSTOMS="0x62e1Bf7e1832EfF1f5336A067B742F70bd6d47B7"
PRIVATEKEY_CUSTOMS="0xa4612f54f9bb4e343bcc6b140363f3a81fd65bd94408e28e60a7d09a457912ee"
ADDRESS_COURIER="0x579166005b7Ea2DB37e90CA0C91bB1C967c6b5Ac"
PRIVATEKEY_COURIER="0x99ef79401c88d2c10fa1003f91015c5bfdc3d1e6a22eea309af3b8cc48bb321d"
```
**NOTE** This procedure may require a few copy-paste rounds. Please make sure to put the right values in the right spots!
The constants associated with the actors are all in the form `ADDRESS_<ACTOR>` and `PRIVATEKEY_<ACTOR>`.
If you wish to customize the system, define the actors you wish, and provide for each role a configuration key/value pair as above. Make sure to remember them for the following step.

To conclude, move to the `CAKE-demo/sh_files` within your container and run
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ ./create_db.sh
``` 
to create the auxiliary relational tables we use in this prototypical implementation of our system to store temporary data (yellow pages, seeds, RSA private keys, etc.).

If you ever wish to reset all the auxiliary relational tables to start from scratch you can run the following command:
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh reset_db.sh
```

## All set!
Congratulations! You have just finished setting up the environment. Feel free to take a well-deserved moment of pride! Then, read next:
[Run CAKE locally](https://github.com/apwbs/CAKE-demo/wiki/Run-CAKE-locally).

