# Supernode List Updating
> **AoS** - Age of stake: the value determines reliability of stake based on stake amount and number of blocks  passed after stake activation, `AoS = StakeAmount * StakeTxBlockNumber`
>
> **BSLSize** - Blockchain-based List Size: number of supernodes in Blockchain-based List.
>
> **PBLSize** - Previous Blockchain-based List Size: number of supernodes selected from previous Blockchain-based List.
>
> **RBLSize** - Random Blockchain-based List Size: number of supernodes randomly selected from Full Blockchain-based List, `RBLSize = BSLSize - PBLSize`.
>
> **ASSize** - Auth Sample Size: number of supernodes in Authorization Sample.
>
> **SASSize** - Sequential Auth Sample Size: number of supernodes selected from Blockchain-based List sequentially.
>
> **RASSize** - Random Auth Sample Size: number of supernodes selected from Blockchain-based List randomly, `RASSize = ASSize - CASSize`.

Active supernode lists are defined on several levels:
* **Full Blockchain-based List** is hosted by a graftnode, and includes all supernodes with valid stake.
* **Blockchain-based** List is hosted by a graftnode, and consists of supernodes with valid stake. This list is completely consistent over the network and can be verified by any graftnode or supernode. To validate an RTA transaction, we select a fixed number of supernodes from Blockchain-based List (this number must be large enough since it will be decreased on the next levels.)
* **Supernode-based List** is hosted by a supernode, and consists of the supernodes from Blockchain-based List, known to send announces. On this level, the list isn't completely consistent over the network but our chance that selected supernodes are online at that moment of time is high. For the next step of RTA validation, we select a fixed number of supernodes from Supernode-based List to participate in the auth sample.
* **Auth Sample List** is the list of supernodes, selected for RTA transaction validation. The current number of supernode in the auth sample is 8.
* Supernode keeps track of other supernodes in the network, using **Announcement List**.

An update of Supernode List is triggered by two events: receiving a new block from graftnode and receiving announce from some supernode.

When a graftnode receives a new block, it must perform the following operations to update Blockchain-based List:
1. Check all transaction in the block and update the supernode list if the block contains new stake transactions.
2. Check trusted re-staking period (TRP) of supernodes in the supernode list and remove supernodes which TRP ended.
3. Check supernode list and start TRP period for supernodes with stake transactions unlocked.

# Selecting Blockchain-based List
To form a Blockchain-based List from Full Blockchain-based List for the current block, graftnode performs the following operations:

1. Gets Full Blockchain-based List and Blockchain-based List for previous block hash.
2. Sorts previous Blockchain-based List by age of stake and randomly selects PBLSize supernodes from it.
3. Sorts Full Blockchain-based List by age of stake and randomly selects RBLSize supernodes from it.

#Selecting Auth Sample List

To form an Auth Sample list, supernode performs the following operations:

1. Retrieves Blockchain-based List per required blockchain height from graftnode.
2. Using the retrieved Blockchain-based List and Announcement List, supernode selects Auth Sample list by:
    1. Sorting Blockchain-based List by age of stake (alternatively, can be based on supernode public identification keys or block number with supernode stake transaction).
    2. Selecting the first SASSize of supernodes from sorted Blockchain-based List. If some of this supernodes are inactive, supernode skips them and gets next until it selects SASSize supernodes.
    3. Extends Blockchain-based List by duplicating supernodes to get at least 256 supernodes in the list.
    4. Retrieving payment id (hexadecimal encoded), splitting it into byte.
    5. Using these one-byte numbers as indexes to select RASSize supernode from extended supernode list. If selected supernode is inactive or has already been selected, supernode increases the index by one and check next supernode in the list until it found active and unselected supernode. Then it moves to the next one-byte number and searches for next supernode.

    Supernode continues this process until it selects the number of supernodes required. (Note: For boost::uuid maximal number of supernode which can be selected using this algorithm is 16. Changing payment id, currently based on uuid, to the one, based on PoS Proxy supernode one-time identification key or even use this key as payment id, allows us to overcome that limitation, and make the index selection deterministic.)
3. The created list of supernodes gets as auth sample supernode list and used for RTA transaction validation.

This algorithm has the following advantages:

1. Consistency, since it based on consistent Blockchain-based List
2. Auth Sample is unique for each payment since it depends from payment id.
3. Can be potentially restored on any graft node or supernode with the probability of supernode activity.
4. Can be extended using metrics of supernode stability. For this can be changed algorithm for extending the supernode list.
5. Auth Sample always has regular participants which always present in the sequential RTA validations.
