# [WIP]
# Requirements
**OS**: Ubuntu **18.04** LTS Bionic

|                 | **Build Requirments** | **Run Requirements** |
| --------------- | --------------------- | -------------------- |
|   **RAM, GB**   |           8           |           2          |
|  **CPU, Cores** |           2           |           2          |
| **Storage, GB** |          100          |          100         |

**Note**: In order to GraftNode (also called the cryptonode) work properly 28680 (P2P) port should be opened for incoming and outgoing traffic. If you are using other ports, please, make sure that you are open P2P port of the cryptonode.

# Installation
## Build Graft Supernode

1. Install git (if not installed already):
```
sudo apt-get install -y git
```
2. Clone Graft Supernode from GitHub repository: [https://github.com/graft-project/graft-ng.git](https://github.com/graft-project/graft-ng.git) 
```
git clone --recursive https://github.com/graft-project/graft-ng.git
```
3. Go to `graft-ng` directory:
```
cd graft-ng
```
4. Switch to `alpha3` branch:
```
git checkout alpha3
```
5. Update submodules:
```
git submodule update --init --recursive
```
6. Install cryptonode dependencies from the list [https://github.com/graft-project/GraftNetwork#dependencies](https://github.com/graft-project/GraftNetwork#dependencies)
  * **Option A** - use following command line:
```
sudo apt-get -y install build-essential cmake \
              pkg-config libboost-all-dev \
              libssl-dev libunwind8-dev \
              liblzma-dev libldns-dev \
              libexpat1-dev doxygen graphviz
```
  * **Option B** -  Execute  “install_dependencies.sh” script [https://github.com/graft-project/GraftNetwork/blob/master/install_dependencies.sh](https://github.com/graft-project/GraftNetwork/blob/master/install_dependencies.sh)
```
./install_dependencies.sh
```
You can find it in the supernode by path `<supernode_project_path>/graft-ng/modules/cryptonode/`.

7. Install supernode dependencies from the list [https://github.com/graft-project/graft-ng/tree/alpha3#dependencies](https://github.com/graft-project/graft-ng/tree/alpha3#dependencies)
```
sudo apt-get -y install build-essential cmake \
                  pkg-config libboost-all-dev \
                  libssl-dev autoconf automake \
                  check libpcre3-dev rapidjson-dev \
                  libreadline-dev
```	
8. Create build directory:
```
mkdir -p <build directory>
cd <build directory>
```
Where `<build directory>` is any directory, for example, `$HOME/supernode`.

9. Run CMake:
```
cmake -DENABLE_SYSLOG=ON <project root>
```
Where `<project root>` is location of your project files; if you downloaded the source into your home directory, it is `$HOME/graft-ng`.

10. Start the build:
 * **Option A (Use single CPU)**:
```
make
```
 * **Option B (Defined CPU affinity)**:
```
make -j4
```
for "-j" param select appropriate number of CPU cores available on your system.

11. Wait until compilation finished.
12. Find Graft Supernode executable (graft_server) in the `<build directory>`.
13. Find Graft Node (graftnoded), Graft Wallet CLI (graft-wallet-cli) executables in the `<build directory>/BUILD/bin`.

## Build Graft Node
