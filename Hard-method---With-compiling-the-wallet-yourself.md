## Method 2. Harder method with compiling.

**This is only needed for people with some linux/terminal experience.**

**Use the Terminal:**

![](https://www.howtogeek.com/wp-content/uploads/2016/10/img_580922a8e723b.png)

_Copy paste all commands individually in the terminal window and press enter after pasting them._

Be sure to update the software, this can take a while:

### Run:
`sudo apt-get update`

### Then:
`sudo apt-get upgrade`

### Then:
`sudo apt-get dist-upgrade`

## After that is done install these:

`sudo apt-get install qt5-default qt5-qmake qtbase5-dev-tools qttools5-dev-tools build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libssl1.0-dev libdb++-dev libqt4-dev libminiupnpc-dev`

### Then:

`mkdir idealcashwallet`

### Then:

`cd idealcashwallet`

### Then:

`git clone https://github.com/codGmer/IdealCoin-Github`

### Then:

`cd IdealCoin-Github`

### Then:

`cd src; cd leveldb; chmod +x build_detect_platform`

### Then:

`cd ..; cd ..`

## Then run the compile command, this can take a couple of hours:

`sudo qmake && sudo make`

## If all went correct you should now have a wallet in the **"IdealCoin-Github"** folder called idealcash-qt.
