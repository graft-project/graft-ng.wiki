h1. General Description

h2. *Stake Transaction*

h1. *_Stake Transaction (StakeTx)_* is a regular Graft Transaction with the following modification:

# The receiver of the transaction is a sender.
# Amount of transaction must correspond to some supernode tier.
# tx_extra must contain the temporary public identifier key.
# The signed transaction must sign with the temporary private identifier key (which corresponding to temporary public identifier key).{warning:title=Lock Validation}We need to investigate the locking transaction mechanism in Loki (or/and other cryptocurrencies) to decide way for unlocking key images. If I'm right, Loki adds expired information inside the transaction, but I'm not sure we really need it.{warning}


h2. *Registration and Announcement of Stake Supernode*

h1. Stake state of a{_} *new supernode*_in the network, which wants to become a *_stake supernode_*, should be approved. For that, the supernode needs to check its balance and generate a *_Stake Transaction_*{_} _with the amount that corresponds to a specific supernode tier. The*_receiver of StakeTx _*is the same supernode and *_tx_extra of StakeTx_*must contain a temporary public identifier key*_,_* generated from private keys of the supernode's wallet. The supernode must sign StakeTx *_twice_*, the first time using regular {_}*wallet keys*_, and the second time using *_temporary private identifier key_*. The signature is to be added to signed stake transaction to guarantee that this supernode is the owner of the identifier key. After signing StakeTx, the supernode sends it to the transaction pool and generate an *_announce_*, which contains temporary public identifier key, wallet public address, wallet private view key and current block number.


h2. *Updating Stake Full Supernode List*

h1. {info:title=Constants}N = 20 - the number of blocks needed to approve StakeTx{info}

Each supernode A checks if StakeTx of supernode B is in the blockchain upon receiving an *_announce_* from B.

# If B's StakeTx is already in blockchain and there are more than N blocks, generated after block with this StakeTx, A adds B to {_}*Stake Full Supernode List*_. If B already presents in *_Stake Full Supernode List_*, A updates announce data, together with its timestamp, in the list.
# If B's StakeTx is already in blockchain and there are less than N blocks, generated after block with this StakeTx, then A adds B to *_Waiting Full Supernode List. _*If B already present in *_Waiting Full Supernode List_*, A updates announce data and the timestamp in the list.
# If StakeTx isn't in the blockchain, A simply ignores this announce and waits for a new one.
Periodically, each *_supernode checks_*the state of supernodes in *_both lists_*. For *_Stake Full Supernode List_*, it checks if StakeTx of each supernode in the list is locked. If StakeTx is unlocked, the supernode removes supernode which owns this StakeTx from Stake Full Supernode List. For *_Waiting Full Supernode List_*, each supernode checks if there are more than N blocks generated after block with StakeTx, owned by some supernode from Waiting Full Supernode List. If such supernode found, it is removed from Waiting Full Supernode List and added to *_Stake Full Supernode List_*.


h1. Step-by-Step Flow

h2. *Stake Supernode Initialization*

h1. 
# During initialization, a supernode checks if its StakeTx is in the blockchain. If no StakeTx found, go to step 2. If the supernode found StakeTx in the blockchain, it checks if the transaction is still locked. If StakeTx is unlocked go to step 2, otherwise go to step 3.
# If StakeTx doesn't exist or is already unlocked, supernode does next operations:
## Check current balance. If a balance is enough to participate in supernode tier go to next substep, otherwise go to step 4.
## Create a new pair of temporary identifier keys.
## Create a new self-addressed transaction with the following parameters: receiver (that is the supernode's wallet address), the amount (equal or bigger than one, required for corresponding supernode tier), tx_extra (temporary public identifier key).
## Sign generated StakeTx, add signature created using temporary private identifier key and send StakeTx.
# The supernode creates announce request with the following fields: wallet public address, wallet private view key, supernode temporary public identifier key, blockchain height, and broadcast it to the network.
# If the supernode doesn't have enough balance, it cannot participate in RTA transaction validation but still can be a proxy supernode. For that, it needs to generate announce request with the following fields: wallet public address, blockchain height, and broadcast it to the network.{note:title=Announce Signature}Each announce request should be signed by stake private keys. Which allow validating announce for any supernode.{note}


h2. *Stake Supernode Periodical Announcement*

h1. 
# A supernode needs to update its status periodically. To do that, the supernode first checks if its StakeTx is unlocked. If the latest StakeTx is unlocked, it must be updated before announced (go to step 2), otherwise move to step 3.
# To update unlocked StakeTx, supernode must create a new stake transaction. That is:
## Check current balance. If a balance is enough to participate in supernode tier go to next substep, otherwise go to step 4.
## Create a new pair of temporary identifier keys.
## Create a new self-addressed transaction with the following parameters: receiver (that is the supernode's wallet address), an amount (equal or bigger than one, required for corresponding supernode tier), tx_extra (temporary public identifier key).
## Sign generated StakeTx, add signature created using temporary private identifier key and send StakeTx.
# Supernode creates new announce request with the following fields: wallet public address, wallet private view key, supernode temporary public identifier key, blockchain height, and broadcast it to the network.
# If supernode hasn't enough balance for some reasons (owner of the supernode can spend some amount of coins after StakeTx unlocking), it cannot participate in RTA transaction validation, but still can be proxy supernode for some clients. For that, it needs to generate announce request with the following fields: wallet public address, blockchain height, and broadcast it to the network.

h2. *Supernode Announce Handling*

h1. 
# When a supernode A receives an announce from supernode B, A needs to check the state of B before adding B to Stake Full Supernode List. For this, A produces the following operations:
## The supernode checks that the announce contains temporary public identifier key and private view key. If the announce contains no such fields, the supernode just skips this announcement. Otherwise, it moves to the next substep.
## Using temporary public identifier key, supernode A tries to find StakeTx of supernode B in the blockchain. If A finds B's StakeTx, it goes to next substep, otherwise, A ignores the announce.
## Supernode A checks how many blocks were generated after block which contains found StakeTx. If there are less than N blocks, A adds B's data (wallet public address, wallet private view key, temporary public identifier key and blockchain height) to Waiting Full Supernode List. Otherwise, it goes to the next substep.
## Since StakeTx is more than N blocks, A needs to check if StakeTx is locked. In case StakeTx is unlocked, A removes B's data from both Stake Full Supernode List and Waiting Full Supernode List if it's there. If StakeTx is locked, A checks the Waiting Full Supernode List, removes B's data from the list, and adds the data (wallet public address, wallet private view key, temporary public identifier key and blockchain height) to Stake Full Supernode List. If the data already presents in Stake Full Supernode List, it's being updated.

h2. *Full Supernode Lists Management*

h1. Supernode A needs to periodically check Stake Full Supernode List and Waiting Full Supernode List to keep the lists up to date.

# For each supernode B in Stake Full Supernode List, A checks B's StakeTx, and if StakeTx is unlocked, A removes B's data from the list.
# For each supernode B in Waiting Full Supernode List, A checks B's StakeTx, if StakeTx is in blockchain and more than N blocks have been generated after block with StakeTx, A removes B's data from Waiting Full Supernode List and adds it to Stake Full Supernode List.

h2. *Stake Transaction Blockchain Validation*

h1. To validate StakeTx, graftnode must validate all key images, and check signature, added to StakeTx, has been generated by temporary private identifier key, corresponding to temporary public identifier key contained in tx_extra of StakeTx.
