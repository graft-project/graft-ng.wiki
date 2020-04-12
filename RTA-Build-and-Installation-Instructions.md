|RTA Testing Release |082019| 
|---|---|
|||

## Release notes:

RTA implements the RTA transaction validation flow as described in: https://github.com/graft-project/DesignDocuments/blob/develop/RFCs/%5BRFC-003-RTVF%5D-RTA-Transaction-Validation-Flow.md

Release includes the reference CLI apps (POS and wallet) to test the flow.

## Known issues:
- Disqualification transactions implementation not merged yet
- RTA validation on cryptonode is shortcut temporarily


## Building and installation

>  NOTE: you can use prebuilt Ubuntu 18.04 x64 binaries: http://graftmainnet.s3.us-east-2.amazonaws.com/rta-devnet-0819/rta_beta20190814_1.tar.gz

1. Follow the instructions on how to build supernode in https://github.com/graft-project/graft-ng/wiki/Supernode-Install-&-Usage-Instruction, using _**develop**_ branch

2. Create directory e.g. `$HOME/graft/rta-beta0819`
```ruby
mkdir -p $HOME/graft/rta-beta0819
```
3. [_optional_] download rta blockchain: http://graftmainnet.s3.us-east-2.amazonaws.com/rta-devnet-0819/lmdb.tar.gz 

```ruby
wget http://graftmainnet.s3.us-east-2.amazonaws.com/rta-devnet-0819/lmdb.tar.gz
```

4. Unpack it to `$HOME/graft/rta-beta0819/node_data/testnet/lmdb`

5. Copy binaries  `$BUILDDIR/supernode`, `$BUILDDIR/config.ini`, `$BUILDDIR/rta-pos-cli`, `$BUILDDIR/rta-wallet-cli`, `$BUILDDIR/BUILD/bin/*` to `$HOME/graft/rta-beta0819` .
 Copy directory `$BUILDDIR/graftlets` to `$HOME/graft/rta-beta0819`

 
6. Use following config file to run graftnoded: https://github.com/graft-project/graft-ng/blob/develop/data/rta-devnet-0719/graft.conf  - copy it to `$HOME/graft/rta-beta0819/node_data/testnet`.  
We also prepared the script to run cryptonode: https://github.com/graft-project/graft-ng/blob/develop/data/rta-devnet-0719/start_node_rta.sh . Copy it to `$HOME/graft/rta-beta0819/` and run;  Make sure your graftnoded synced with this network: http://54.88.179.186:8081/

7. Create wallet and request funds by contacting admins in the main TG group. 

> Please note - cryptonode started with config above runs RPC on port 28681 so you'll have to specify it explicitly while working with wallet (`--daemon-address localhost:28681`)

8. Create wallets for supernode,  PoS and Wallet

9. Setup supernode using manual: https://github.com/graft-project/graft-ng/wiki/Supernode-Install-&-Usage-Instruction#graft-supernode-configuration

10.[_optional_] Send stake amount to supernode's wallet

11. Send some amount to the Wallet's wallet

## Running and testing

1. Make sure cryptonode and supernode running, check your local supernode with request:
```ruby
curl http://localhost:28690/debug/supernode_list/1
```
Make sure you see your supernode in the output


2. Copy helper [script](https://github.com/graft-project/graft-ng/blob/develop/src/apps/test_runner.py) to the directory where you copied binaries (`$BINDIR`), make sure it executable (`chmod a+x test_runner.py`). Use this script to automate `rta-wallet-cli` and `rta-pos-cli` apps:
```ruby
./test_runner.py --wallet-path <path_to_your_clients_wallet> --pos-wallet <pos_wallet_address> [[--period XX] [--supernode-address=<your_supernode_address>] [--cryptonode-address=<your_cryptonode_address>]]]
```
`period` defines repeat interval in seconds, 120 seconds by default. Script will run both `rta-wallet-cli` and `rta-pos-cli` apps in parallel so they process rta transaction. Sale amount is 12.345 GRFT. It will be possible to specify sale amount in next versions.

Also you can run the same manually as described  below. p.3,4,5 are optional in case you want to process it manually

3. [optional] Open another terminal (or new window in tmux/screen), go to directory where you copied binaries (`$BINDIR`), copy wallet files you created previously here and run **"rta-wallet-cli"** like this:
```ruby
./rta-wallet-cli --wallet-path <your-wallet-name>
```

By default it expects supernode available at `localhost:28690`, cryptonode's RPC at `localhost:28681`. It will open wallet, refresh it,  print the balance and wait for a user pressed `<Return>` key to continue processing

4. [optional] Open one more terminal (or new window in tmux/screen), pick wallet address you created for a PoS, go to directory with binaries (`$BINDIR`), and run:
```ruby
./rta-pos-cli --wallet-address <wallet-address-PoS> --amount <sale-amount>
```
This will initiate the sale. Right after this switch to the terminal with "waiting" **rta-wallet-cli** app and press `<Return>`. This will process the payment.

5. [optional] Next switch to the terminal with **rta-pos-cli** and see how Sale is processed.
