- [Initialize CAKE application](#initialize-cake-application)
- [Message ciphering](#message-ciphering)
- [Access to data](#access-to-data)

### Initialize CAKE application
Running the `sh initialize.sh` command you can initialize CAKE. This command resets the databases and reads the actors' keys and SKM's keys, and stores the defined attributes on the blockchain. 

### Message ciphering
Firstly, open the .env file and add these two lines `.env: HEADER=64
SDM_PORT=5050`.

Run the SDM server with `python3 sdm_server.py`. From the terminal you will be able to read what is the address used by the server. Copy and paste it into the .env file, assigning it to the 'SERVER' constant. For example:
```
SERVER = "100.112.179.123"
```
Open a new terminal with `docker exec -it cake_ethereum_container bash` and move in `cd CAKE-demo/architecture`. In the .env file assign the value of your Organization Name decided when you create the certificates 
in a constant called `SERVER_SNI_HOSTNAME.` For example `SERVER_SNI_HOSTNAME='Sapienza'`.

The message to be encrypted must be saved in the path 'CAKE-Ethereum/architecture/file/data.json'. The following example is an instance of a message to be encrypted.

```json
{
    "ID": "SGML",
    "SortAs": "LMGS",
    "GlossTerm": "Standard Generalized Markup Language",
    "Acronym": "GSML",
    "Abbrev": "ISO 8879:1986",
    "Specs": "928162",
    "Dates": "NOW"
}
```

Then run `sh data_owner.sh` to make an handshake and a ciphering request. 
In the `python3 sdm_server.py terminal` you can see the slices id values, along with the message id. the ipfs hash and the transaction hash. For example:
```
[STARTING] server is starting...
[LISTENING] Server is listening on 172.17.0.2
[NEW CONNECTION] ('172.17.0.2', 58680) connected.
[ACTIVE CONNECTIONS] 1
Handshake successful
slice id: 11405747102899531556
slice id: 3622467048620169296
slice id: 8386550832079592906
message id: 6389222717092303342
ipfs hash: QmXoat6pFTVWqahzXvCQTgQ37y7GjUjCBikqFe2cYGUyCi
```
### Access to data
To send a request via SSL, open the 'client.sh' file, specify the constants like 'reader_address', 'message_id' and 'slice_id.
Open a new terminal with `docker exec -it cake_ethereum_container bash`, move in `cd CAKE-demo/architecture`, add `SKM_PORT=5051` in the .env file, finally run `sh client.sh`. 
If the policy allows it, you will read the data you requested on the terminal.