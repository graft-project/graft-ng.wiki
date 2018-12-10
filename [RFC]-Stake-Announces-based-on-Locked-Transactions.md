# General Description

## Stake Transaction

**Stake Transaction (StakeTx)** is a regular Graft transaction with the following modification:

1. The receiver of the transaction is a sender.
1. Amount of transaction must correspond to some supernode tier.
1. tx_extra must contain the temporary public identifier key.
1. The signed transaction must sign with the temporary private identifier key (which corresponding to temporary public identifier key.)

> **Lock Validation** We need to investigate the locking transaction mechanism in Loki (or/and other cryptocurrencies) to decide way for unlocking key images. If I'm right, Loki adds expired information inside the transaction, but I'm not sure we really need it.

## Registration and Announcement of Stake Supernode

Stake state of a **new** supernode, which wants to become a **stake** supernode, should be validated. To support such validation, the supernode needs to generate a self-addressed **Stake Transaction** with the amount that corresponds to a specific supernode tier. **tx_extra** field of the transaction must contain a temporary public identifier key, generated from private keys of the supernode's wallet. The supernode must sign the StakeTx **twice**, the first time using regular wallet keys, and the second time using temporary private identifier key. The signature is to be added to signed stake transaction to guarantee that this supernode is the owner of the identifier key. After signing the StakeTx, the supernode sends it to the transaction pool, generates and broadcasts an announce, which contains temporary public identifier key, wallet public address, wallet private view key and current block number.

## Updating Stake Full Supernode List

> **Constants** N = 20 - the number of blocks needed to approve StakeTx{info}

Each supernode _A_ checks if StakeTx of supernode _B_ is in the blockchain upon receiving an announce from _B_.

1. If _B_'s StakeTx is already in blockchain and there are more than N blocks, generated after block with this StakeTx, _A_ adds _B_ to **Stake Full Supernode List**. If _B_ already presents in the list, _A_ updates announce data and its timestamp.
1. If _B_'s StakeTx is already in the blockchain and there are less than N blocks, generated after StakeTx block, _A_ adds _B_ to **Waiting Full Supernode List**. If _B_ already presents in the list, _A_ updates announce data and the timestamp.
1. If the StakeTx isn't in the blockchain, _A_ simply ignores this announce and waits for another one.

Periodically each supernode checks state of the elements in both lists. In **Stake Full Supernode List**, it seeks a supernode with StakeTx unlocked, and removes the member from the list. In **Waiting Full Supernode List**, each supernode looks for an owner of at least N-block old StakeTx, and moves it to **Stake Full Supernode List**.


# Step-by-Step Flow

## Stake Supernode Initialization

1. During initialization, a supernode checks if its StakeTx is in the blockchain. If no StakeTx found, go to step 2. If the supernode found StakeTx in the blockchain, it checks if the transaction is still locked. If StakeTx is unlocked go to step 2, otherwise go to step 3.
2. If StakeTx doesn't exist or is already unlocked, supernode does next operations:
    1. Check current balance. If a balance is enough to participate in supernode tier go to next substep, otherwise go to step 4.
    2. Create a new pair of temporary identifier keys.
    3. Create a new self-addressed transaction with the following parameters: receiver (that is the supernode's wallet address), the amount (equal or bigger than one, required for corresponding supernode tier), tx_extra (temporary public identifier key).
    4. Sign generated StakeTx, add signature created using temporary private identifier key and send StakeTx.
3. The supernode creates announce request with the following fields: wallet public address, wallet private view key, supernode temporary public identifier key, blockchain height, and broadcast it to the network.
4. If the supernode doesn't have enough balance, it cannot participate in RTA transaction validation but still can be a proxy supernode. For that, it needs to generate announce request with the following fields: wallet public address, blockchain height, and broadcast it to the network.
> **Announce Signature** Each announce should be signed by stake private keys. Which allow validating announce for any supernode.


## Stake Supernode Periodic Announcement

1. A supernode needs to update its status periodically. To do that, the supernode first checks if its StakeTx is unlocked. If the latest StakeTx is unlocked, it must be updated before announced (go to step 2), otherwise move to step 3.
2. To update unlocked StakeTx, supernode must create a new stake transaction. That is:
    1. Check current balance. If a balance is enough to participate in supernode tier go to next substep, otherwise go to step 4.
    2. Create a new pair of temporary identifier keys.
    3. Create a new self-addressed transaction with the following parameters: receiver (that is the supernode's wallet address), an amount (equal or bigger than one, required for corresponding supernode tier), tx_extra (temporary public identifier key).
    4. Sign generated StakeTx, add signature created using temporary private identifier key and send StakeTx.
3. Supernode creates new announce request with the following fields: wallet public address, wallet private view key, supernode temporary public identifier key, blockchain height, and broadcast it to the network.
4. If supernode hasn't enough balance for some reasons (owner of the supernode can spend some amount of coins after StakeTx unlocking), it cannot participate in RTA transaction validation, but still can be proxy supernode for some clients. For that, it needs to generate announce request with the following fields: wallet public address, blockchain height, and broadcast it to the network.

## Supernode Announce Handling

When a supernode A receives an announce from supernode _B_, _A_ needs to check the state of _B_ before adding _B_ to Stake Full Supernode List. For this, _A_ produces the following operations:
1. The supernode checks that the announce contains temporary public identifier key and private view key. If the announce contains no such fields, the supernode just skips this announcement. Otherwise, it moves to the next substep.
2. Using temporary public identifier key, supernode _A_ tries to find StakeTx of supernode _B_ in the blockchain. If _A_ finds _B_'s StakeTx, it goes to next substep, otherwise, _A_ ignores the announce.
3. Supernode _A_ checks how many blocks were generated after block which contains found StakeTx. If there are less than N blocks, _A_ adds _B_'s data (wallet public address, wallet private view key, temporary public identifier key and blockchain height) to Waiting Full Supernode List. Otherwise, it goes to the next substep.
4. Since StakeTx is more than N-block old, _A_ needs to check if StakeTx is locked. In case StakeTx is unlocked, _A_ removes _B_'s data from both Stake Full Supernode List and Waiting Full Supernode List if it's there. If StakeTx is locked, _A_ checks the Waiting Full Supernode List, removes _B_'s data from the list, and adds the data (wallet public address, wallet private view key, temporary public identifier key and blockchain height) to Stake Full Supernode List. If the data already presents in Stake Full Supernode List, it's being updated.

## Full Supernode Lists Management

Supernode _A_ needs to periodically check Stake Full Supernode List and Waiting Full Supernode List to keep the lists up to date.

1. For each supernode _B_ in Stake Full Supernode List, _A_ checks _B_'s StakeTx, and if StakeTx is unlocked, _A_ removes _B_'s data from the list.
2. For each supernode _B_ in Waiting Full Supernode List, _A_ checks _B_'s StakeTx, if StakeTx is in blockchain and more than N blocks have been generated after block with StakeTx, _A_ removes _B_'s data from Waiting Full Supernode List and adds it to Stake Full Supernode List.

## Stake Transaction Blockchain Validation

To validate StakeTx, graftnode must validate all key images, and check signature, added to StakeTx, has been generated by temporary private identifier key, corresponding to temporary public identifier key contained in tx_extra of StakeTx.


***


Please provide your feedback @ https://github.com/graft-project/graft-ng/issues/176