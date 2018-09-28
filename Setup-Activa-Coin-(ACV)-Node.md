# Make sure your system is up-to-date

sudo apt-get install git

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils

sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev

sudo apt-get install libboost-all-dev

sudo apt-get install software-properties-common

sudo add-apt-repository ppa:bitcoin/bitcoin

sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev

sudo apt-get install libminiupnpc-dev

sudo apt-get install libzmq3-dev

///
//
//
//
///

sudo apt-get update

sudo apt-get install git

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils

sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev

sudo apt-get install libboost-all-dev

sudo apt-get install software-properties-common

sudo add-apt-repository ppa:bitcoin/bitcoin

sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev

sudo apt-get install libminiupnpc-dev

sudo apt-get install libzmq3-dev

sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

sudo apt-get install libqt4-dev libprotobuf-dev protobuf-compiler

///
//
//
//
///

sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

sudo apt-get install libqt4-dev libprotobuf-dev protobuf-compiler

git clone (link of activacoin git)

///
//
//
//
///

cd Activaconwallet/src

make -f makefile.unix

./activa [tab]

cd /root

ls -a

nano /.activacoin/activacoin.conf
	Input:
		server=1
		addnode=198.211.113.187
		rpcuser=rpcuser
		rpcpassword=rpcpassword
		listen=1
		ok great now press ctrl + o and enter and then ctrl + x and enter
	///
		cd .activacoin
		ls -a
		sudo nano activacoin.conf
		ls -a

cd /root

cd Activacoinwallet/src

./activacoin &
	ls -a

./activacoin getinfo

///
//
//
//
///

alertnotify=echo %s | mail -s "Activacoin Node Alert" activacoin.com@gmail.com