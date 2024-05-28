- [Docker container](#docker-container)
- [Generate SSL Certificates](#generate-ssl-certificates)
- [Contracts deployment](#contracts-deployment)
- [Set environment](#set-environment)

### Docker container
All these steps are for Linux (Ubuntu) operating system. If you use another OS and have some issues, please do not hesitate to contact `edoardo.marangone@uniroma1.it` for help. 

The easiest and fastest way to run the system starts with the installation of Docker. Run `curl -fsSL https://get.docker.com -o get-docker.sh` and then `sudo sh get-docker.sh`. Then, 
run `sudo chmod 666 /var/run/docker.sock`.
Then, download the corresponding Docker Image for the Ethereum implementation stored 
at [Docker Hub](https://hub.docker.com/repository/docker/apwbs/cake/general) with the command `docker pull apwbs/cake:cake_ethereum`.

Clone this repo on your computer with `git clone https://github.com/apwbs/CAKE-demo.git`. 
After that, start one or more containers from the image previously downloaded. To do this, run `docker images` and copy the 'image id' of the cake_ethereum image created at the previous step. Then, 
run `docker run -it --name cake_ethereum_container --network host -v PATH_TO_REPO_FOLDER/CAKE-demo/:/CAKE-demo image_id` 
to create a container starting from that image. To run the first instance of a container, once created, run `docker start cake_ethereum_container`, then run 
`docker attach cake_ethereum_container`. To run other independent instances of the same container run `docker exec -it cake_ethereum_container bash`. 
Running other instances (from the second on) of the same container with `docker start` and `docker attach` will not make them independent. 
Every command in one instance will be applied also in the other instances. Using `docker exec` you can open as many independent containers as you like.

### Generate SSL Certificates
This step consists in generating the SSL certificates necessary for the communication between the different components of the system. 
In the `architecture` folder, create a new directory named `Keys` , go inside that folder, run `sudo chmod 777 .` and  then run the following command:
```python
openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout server.key -out server.crt
```

Fill in the requested data on the terminal. For example:
```
Country Name (2 letter code) [AU]:IT
State or Province Name (full name) [Some-State]:IT
Locality Name (eg, city) []:Rome
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Sapienza
Organizational Unit Name (eg, section) []:Sapienza
Common Name (e.g. server FQDN or YOUR name) []:Sapienza
Email Address []:sapienza@sapienza.it
```

Then, run the following command 
```python
openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout client.key -out client.crt
```

and fill in the required data like before. For example:
```
Country Name (2 letter code) [AU]:IT
State or Province Name (full name) [Some-State]:IT
Locality Name (eg, city) []:Rome
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Sapienza
Organizational Unit Name (eg, section) []:Sapienza
Common Name (e.g. server FQDN or YOUR name) []:Sapienza
Email Address []:sapienza@sapienza.it
```

### Contracts deployment
[Download Ganache](https://archive.trufflesuite.com/ganache/). Open a simple terminal and run `chmod a+x GANACHE_NAME_FILE` and then
`./GANACHE_NAME_FILE`. For example: `./ganache-2.7.1-linux-x86_64.AppImage`. Create a workspace and copy the RPC SERVER, for example `127.0.0.1`, at line 100 of the truffle-config.js file.

Then, the smart contracts have to be deployed on the blockchain. Navigate to the `blockchain` folder.
Then run `truffle migrate --network development` and wait for the deployment of the contract on chain.

### Set environment
After deploying the contract, create a file named `.env` in the `architecture` folder.
Open the file with an editor and compile it saving the blockchain address of the smart contract deployed in the previous step like in the example:   
```python
SMART_CONTRACT_CAKE_ETH="0x00000000219ab540356cBB839Cbe05303d7705Fa"
```

After that compile the following entries with the addresses and private keys of the Ganache workspace.
Pay attention to the formatting. The constants associated of the actors must be in the form 'NAME_PRIVATEKEY' and 'NAME_ADDRESS'.
If you want a simple and fast initialization, fill in the provided entries. If you want to customize the system, give the names you want to the constants, but remember them for the following step.

```python
PRIVATEKEY_MANUFACTURER=""
ADDRESS_MANUFACTURER=""
PRIVATEKEY_SUPPLIER1=""
ADDRESS_SUPPLIER1=""
PRIVATEKEY_SUPPLIER2=""
ADDRESS_SUPPLIER2=""
PRIVATEKEY_CERTIFIER=""
ADDRESS_CERTIFIER=""
SKM_ADDRESS=""
SKM_PRIVATEKEY=""
SDM_ADDRESS=""
SDM_PRIVATEKEY=""
```

Run `sh create_db.sh` to create the necessary databases.

Open a new terminal with `docker exec -it cake_ethereum_container bash` and run `ipfs daemon`.