Welcome to the IdealCoin-Github wiki!

use the Terminal: ![](https://www.howtogeek.com/138281/the-htg-guide-to-getting-started-with-raspberry-pi/)

copy paste all commands individually:

install these:

`sudo apt-get install qt5-default qt5-qmake qtbase5-dev-tools qttools5-dev-tools build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libssl1.0-dev libdb++-dev sudo apt-get install libqt4-dev libminiupnpc-dev`

then:

`mkdir idealcashwallet`

then:

`cd idealcashwallet`

then:

`git clone https://github.com/codGmer/IdealCoin-Github`

then:

`cd IdealCoin-Github`

then: 

`cd src; cd leveldb; chmod +x build_detect_platform`

then:

`cd ..; cd ..`

then:

`sudo qmake && sudo make`

if all went correct you should now have a wallet in the folder called idealcash-qt.