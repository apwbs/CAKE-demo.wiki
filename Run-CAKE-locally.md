- [Initialize CAKE application](#initialize-cake-application)
- [Document ciphering](#document-ciphering)
- [Access to data](#access-to-data)

## Initialize the CAKE application
Every time you wish to play with CAKE, a terminal with the container instance up and running is necessary.
If the [previously](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations) created container is still up and running on your computer, you can skip the following command.
Otherwise, run:
```terminal
edo@ubuntu-home:~$ docker start cake_ethereum_container && docker attach cake_ethereum_container
```

In any case, we have something new to do: Start IPFS as follows from within the aforementioned container instance:
```terminal
edo@docker-container:~$ ipfs daemon
```
Let this service instance run on its own. We are not going to meddle with it for a while.

NOTE: You also need to restart Ganache if you closed it. Navigate to the Ganache folder with a new terminal and run:
```terminal
edo@ubuntu-home:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract).

If you encounter a permission error, re-run:
```terminal
edo@ubuntu-home:~$ sudo chmod 666 /var/run/docker.sock
```

Then, open a _new_ terminal and type
```terminal
edo@ubuntu-home:~$ docker exec -it cake_ethereum_container bash
```

To initialize CAKE using the `roles.json` file in the `CAKE-demo/json_files` folder, run 
the following commands from the `CAKE-demo/sh_files` folder. \
1. 
Store on chain the public key of the readers. Let us begin, e.g., with the economic operator:
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh certification_readers.sh --reader ECONOMICOPERATOR
```
ECONOMICOPERATOR is one of the actors (see the discussion about the `<ACTOR>` placeholder in the [Requirements, installation and preliminary operations](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations) page). Then, run this command for all the remaining actors (in this case: ECONOMICOPERATOR, CUSTOMS and COURIER):
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh certification_readers.sh --reader CUSTOMS && \
    sh certification_readers.sh --reader COURIER
```
 \
2. 
Certify the Secure Key Manager (SKM) by storing its public key on chain:
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh certification_skm.sh
```
 \
3. Store all the necessary metadata about readers, including their attributes and blockchain account addresses. You can find the following set of default values in `CAKE-demo/json_files/roles.json`:
```json
{
    "ECONOMICOPERATOR": "ECONOMICOPERATOR",
    "CUSTOMS": "CUSTOMS",
    "COURIER": "COURIER"
}
```

Assuming your prompt is still located in `CAKE-demo/sh_files`, type the following line from within the container instance:
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh certification.sh --input ../json_files/roles.json
```
Should you have defined a custom metadata file (say, `$CUSTOM_FILE`), give this command to the terminal:
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh certification.sh --input $CUSTOM_FILE
``` 
The registration of the actors’ metadata triggers the start of a new process instance. You should read among the output lines something like the following:
```
process instance id: 4060347763325004880
```
The process instance identifier will be added to the `CAKE-demo/src/.env` file.

## Document ciphering
Firstly, open the `.env` file in the `CAKE-demo/src` folder with 
```terminal
edo@docker-container:/CAKE-demo/src#:~$ nano .env
```
and add these two lines:
```python
HEADER=64
SDM_PORT=5050
```

Run the SDM server in the `CAKE-demo/src` folder with 
```terminal
edo@docker-container:/CAKE-demo/src#:~$ python3 sdm_server.py
``` 
In the terminal, you should be able to read the IP address of the server in a line like the following one:
```
[LISTENING] Server is listening on 100.112.179.123
```
Open a new terminal with 
```terminal
edo@ubuntu-home:~$ docker exec -it cake_ethereum_container bash
``` 
and move to the `CAKE-demo/src` folder.
Copy and append the running server’s IP address to the `CAKE-demo/src/.env` file, assigning it to the `SERVER` constant. For example:
```python
SERVER="100.112.179.123"
```
In the `.env` file, assign the value of the _Common Name_ you indicated when you created the [SSL certificates of your server](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations#generate-the-ssl-certificates) in a constant called `SERVER_SNI_HOSTNAME`. For example: 
```python
SERVER_SNI_HOSTNAME='DI-Sapienza'
```

The text documents or binary files to be encrypted must be saved into a folder (from now on, `$PATH_TO_INPUTFILES_FOLDER`). In this example, we use the `CAKE-demo/input_files` folder, where three example items are preloaded (`Import_Declaration.pdf`, `Declaration_of_Conformity.pdf`, and
`Transport_Document.pdf`).

A set of default policies to access the items is saved in the `CAKE-demo/json_files/policies.json` file:
```json
{
    "Import_Declaration.pdf": "(ECONOMICOPERATOR or CUSTOMS)",
    "Declaration_of_Conformity.pdf": "(CUSTOMS or ECONOMICOPERATOR or COURIER)",
    "Transport_Document.pdf": "(ECONOMICOPERATOR or CUSTOMS or COURIER)"
}
```
You can write your own policies, but they must be in a `.json` format, structured like the lines above (one policy per filename, which we assume to be unique). More details about the syntax can be found in the [demo paper](https://arxiv.org/abs/2405.04152). We shall refer to the policy file as `$POLICIES_FILE`.

To complete the handshake and send a ciphering request, run the following command from within `CAKE-demo/src`:
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh data_owner_files.sh --sender_address $SENDER_ADDRESS --input $PATH_TO_INPUTFILES_FOLDER --policies $POLICIES_FILE
``` 
For example, we make the CUSTOMS actor (address `0x62e1Bf7e1832EfF1f5336A067B742F70bd6d47B7`) request the encryption of all files in `../input_files/` with the `../json_files/policies.json` policies with the following command: 
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh data_owner_files.sh --sender_address 0x62e1Bf7e1832EfF1f5336A067B742F70bd6d47B7 --input ../input_files/ --policies ../json_files/policies.json
```
In the terminal where the SDM is running (after the `python3 sdm_server.py` command) you can see the id's associated to every file (in the CAKE context, _slices_), along with the message id, the IPFS hash and the transaction hash. For example:
```
[STARTING] server is starting...
[LISTENING] Server is listening on 100.112.179.123
[NEW CONNECTION] ('100.112.179.123', 52270) connected.
[ACTIVE CONNECTIONS] 1
Handshake successful
Import_Declaration slice id: 473329066141510081
Declaration_of_Conformity slice id: 7157805579434881865
Transport_Document slice id: 12120001746065035142
message id: 18360168247307130033
ipfs hash: QmdRE8EQQK2kjkV86GECVHCPrR18sTuUVu8QDsFSBGVpvb
tx_hash: 0x9e218c8c8c74340c1a4ceeb9cf8b0c5324c91128d0883e2788a7aed367345622
```
Keep somewhere the IPFS hash to continue with the next step! We will call it `$IPFS_HASH` (in this example, `QmdRE8EQQK2kjkV86GECVHCPrR18sTuUVu8QDsFSBGVpvb`). Do the same with the message ID (henceforth, `$MESSAGE_ID`) and one of the slice IDs (henceforth, `$SLICE_ID)`.

### Access to data
If you want to see the encrypted document stored on IPFS, run the following command from within a terminal that has an open container:
```terminal
edo@docker-container:~$ ipfs cat $IPFS_HASH
```
For example: `ipfs cat QmdRE8EQQK2kjkV86GECVHCPrR18sTuUVu8QDsFSBGVpvb`.

It is absolutely incomprehensible, isn't it? To read the decrypted data, open a new terminal with 
```terminal
edo@ubuntu-home:~$ docker exec -it cake_ethereum_container bash
```
Move to `CAKE-demo/` and create a folder that is going to contain the output files. For this example, run
```terminal
edo@docker-container:/CAKE-demo/#:~$ mkdir output_files
```
Then, move to `CAKE-demo/src`, add `SKM_PORT=5051` in the `.env` file and run 
```terminal
edo@docker-container:/CAKE-demo/src#:~$ python3 skm_server.py 
```
In the previous terminal with a running container (or in a new one started with `docker exec -it cake_ethereum_container bash && cd CAKE-demo/sh_files`) 
run 
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh client_files.sh --reader_address $ETHEREUM_READER_ADDRESS --message_id $MESSAGE_ID --slice_id $SLICE_ID --output_folder $PATH_TO_OUTPUT_FOLDER
```
where `$ETHEREUM_READER_ADDRESS` is the address of one of the actors (to simplify the workflow, we spare you the pain of the authentication phase that is necessary to ensure that the request comes from the actor who has the associated private and public key), and `$MESSAGE_ID` and `$SLICE_ID` are the identifiers of the message and the item you wish to inspect, respectively.

For example: 
```terminal
edo@docker-container:/CAKE-demo/sh_files#:~$ sh client_files.sh --reader_address 0xB287c064C30B201373AC8dCCB48fEA9B8434f10e --message_id 18360168247307130033 --slice_id 473329066141510081 --output_folder ../output_files/
```
A bit of context: With the `client_files.sh` command above, first a handshake is performed. Then, a key is produced. Finally, the decryption phase is completed.
If the policy allows it, you will see the requested item in clear in the output folder you specified.

That’s it. Have fun!