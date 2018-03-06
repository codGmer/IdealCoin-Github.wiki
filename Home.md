Welcome to the IdealCoin-Github wiki! Edited by codGmer with easy instructions.


***
**Method 1. Easiest method without compiling.**

***
**Method 2. Harder method with compiling.**

This is only needed for people with some linux/terminal experience.

use the Terminal: 
![](https://www.howtogeek.com/wp-content/uploads/2016/10/img_580922a8e723b.png)

copy paste all commands individually in the terminal window and press enter after pasting them:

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
