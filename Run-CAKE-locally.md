- [Initialize CAKE application](#initialize-cake-application)
- [Document ciphering](#document-ciphering)
- [Access to data](#access-to-data)

## Initialize CAKE application
Every time you wish to play with CAKE, a terminal with the container instance up and running is necessary.
If the [previously](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations) created container is still up and running on your computer, you can skip the following command.
Otheriwse, run:
```
docker start cake_ethereum_container && docker attach cake_ethereum_container
```

In any case, we have something new to do: Start IPFS as follows from within the aforementioned container instance:
```
ipfs daemon
```
Let this service instance run on its own. We are not going to meddle with it for a while.

Then, open a _new_ terminal and type
```
docker exec -it cake_ethereum_container bash
```


[DA TOGLIERE. SALTA!
To initialize CAKE using the `roles.json` file in the `CAKE-demo/json_files` folder, run 
```
sh certification_simple.sh --input PATH_TO_roles.json_FILE
```
This command reads the actors' keys and SKM's keys and stores the defined attributes on the blockchain. \
FINO A QUI!]

To initialize CAKE using the `roles.json` file in the `CAKE-demo/json_files` folder, run 
the following commands from the `CAKE-demo/sh_files` folder: \
1. 
```
sh certification_readers.sh --reader MANUFACTURER
```
Where MANUFACTURER is one of the `<ACTOR>` you chose. Run this command for all the `<ACTOR>` (Readers). In this case: MANUFACTURER, SUPPLIER1 and SUPPLIER2. \
2. 
```
sh certification_skm.sh
```
to certify the SKM. \
3. 
```
sh certification.sh --input PATH_TO_roles.json_FILE
``` 
to store all the necessary metadata on the blockchain. For example \
```
sh certification.sh --input ../json_files/roles.json
```

If you want to customize the Readers and put your own `<ACTOR>` (the ones you put in the .env file in the [initialization step](https://github.com/apwbs/CAKE-demo/wiki/Requirements,-installation-and-preliminary-operations) completed before), 
modify the `roles.json` file in the `CAKE-demo/json_files` folder. Put the attributes you want to give to the Readers like in the following example:
```json
{
    "MANUFACTURER": "MANUFACTURER",
    "SUPPLIER1": ["SUPPLIER", "ELECTRONICS"],
    "SUPPLIER2": ["SUPPLIER", "MECHANICS"]
}
```

## Document ciphering
Firstly, open the .env file in the `CAKE-demo/src` folder with 
```
nano .env
```
and add these two lines:
```
HEADER=64
SDM_PORT=5050
```

Run the SDM server in the `CAKE-demo/src` folder with 
```
python3 sdm_server.py
``` 
In the terminal you should be able to read the IP address of the server. 
Copy and paste it into the .env file in the `CAKE-demo/src`, assigning it to the 'SERVER' constant. For example:
```
SERVER = "100.112.179.123"
```
Open a new terminal with 
```
docker exec -it cake_ethereum_container bash
``` 
and move in the `CAKE-demo/src` folder. In the .env file assign the value of your Organization Name decided when you create the certificates 
in a constant called `SERVER_SNI_HOSTNAME.` For example `SERVER_SNI_HOSTNAME='Sapienza'`.

The documents/files to be encrypted must be saved into a folder. In this example the `CAKE-demo/input_files` folder.

The policies to access the files are saved in the `CAKE-demo/json_files/policies.json` file. You can write your own policies, but they must be in a .json format. The following is an example of how the policies must be written.
```json
{
    "policies": "['(MANUFACTURER or SUPPLIER)'], ['(MANUFACTURER or (SUPPLIER and ELECTRONICS))'], ['(MANUFACTURER or (SUPPLIER and MECHANICS))']"
}
```

Then, run 
```
sh data_owner_files.sh --input PATH_TO_INPUTFILES_FOLDER --policies PATH_TO_policies.json_FILE
``` 
to make a handshake and a ciphering request. 
For example: 
```
sh data_owner_files.sh --input ../input_files/ --policies ../json_files/policies.json
```
In the `python3 sdm_server.py` terminal you can see the slices id values, along with the message id, the ipfs hash and the transaction hash. For example:
```
[STARTING] server is starting...
[LISTENING] Server is listening on 100.112.179.123
[NEW CONNECTION] ('100.112.179.123', 52270) connected.
[ACTIVE CONNECTIONS] 1
Handshake successful
slice id: 473329066141510081
slice id: 7157805579434881865
slice id: 12120001746065035142
message id: 18360168247307130033
ipfs hash: QmdRE8EQQK2kjkV86GECVHCPrR18sTuUVu8QDsFSBGVpvb
tx_hash: 0x9e218c8c8c74340c1a4ceeb9cf8b0c5324c91128d0883e2788a7aed367345622
```
### Access to data
If you want to see the encrypted document stored on IPFS run, in a terminal that has an open container,
```
ipfs cat IPFS_HASH
```
For example: `ipfs cat QmdRE8EQQK2kjkV86GECVHCPrR18sTuUVu8QDsFSBGVpvb`.

To access the data, open a new terminal with 
```
docker exec -it cake_ethereum_container bash
```
move in `cd CAKE-demo/src`, 
add `SKM_PORT=5051` in the .env file in the `CAKE-demo/src/ folder`, and run 
```
python3 skm_server.py 
```
In the previous terminal with an opened container (or in a new one started with `docker exec -it cake_ethereum_container bash` and then `cd CAKE-demo/sh_files`) 
run 
```
sh client_files.sh --reader_address ETHEREUM_READER_ADDRESS --message_id MESSAGE_ID --slice_id SLICE_ID --output_folder PATH_TO_OUTPUT_FOLDER
```

For example: 
```
sh client_files.sh --reader_address 0xB287c064C30B201373AC8dCCB48fEA9B8434f10e --message_id 18360168247307130033 --slice_id 473329066141510081 --output_folder ../output_files/
```

With this command, first a handshake is performed. Then, a key is produced and finally there is the decryption phase.
If the policy allows it, you will see the file/document in the output folder you specified.