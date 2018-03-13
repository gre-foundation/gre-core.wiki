# Ubuntu 16.04 LTS
Ubuntu 16.04 LTS ships with Boost 1.58 libraries, so no need to build from source.

    sudo apt install libboost-all-dev
    
The following dependencies were necessary for a clean install of Ubuntu 16.04 LTS:

    sudo apt-get install cmake make libbz2-dev libdb++-dev libdb-dev libssl-dev openssl libreadline-dev autoconf libtool git ntp

if you want to enable elastic search plugin (which is enabled by default)

    sudo apt-get install libcurl4-openssl-dev

## Build BitShares Core

    cd ..
    git clone https://github.com/bitshares/bitshares-core.git
    cd bitshares-core
    git submodule update --init --recursive
    cmake -DBOOST_ROOT="$BOOST_ROOT" -DCMAKE_BUILD_TYPE=Release .
    make 

## Where to find executable
    witness_node: programs/witness_node/witness_node
    cli_wallet: programs/cli_wallet/cli_wallet
    delayed_node: programs/delayed_node/delayed_node
    utils: programs/genesis_util/get_dev_key