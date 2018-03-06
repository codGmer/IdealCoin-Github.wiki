# Welcome to the IdealCoin-Github wiki! Edited by codGmer with easy instructions.


***
## Method 1. Easy method without compiling.

This is the GUI version guide, hook a monitor or tv to the Raspberry PI alongside a mouse and keyboard.

### Go to the Raspberry PI, and open the webbrowser 

1. Open this url on the browser:
[https://github.com/codGmer/IdealCoin-Github/releases](https://github.com/codGmer/IdealCoin-Github/releases)

2. Download the _idealcash-qt_ file, left click on the _idealcash-qt_.

![Open this url and download the idealcash-qt](https://i.gyazo.com/ac03da9cbe73ddd308e2ad11c44d6508.gif)

3. Left click the arrow on the downloaded file and left click _Show in folder_ as shown here:

![Click The downloaded file](https://i.gyazo.com/35ec2e127f20c6e49de696c62c73b01b.gif)

4. Right click the downloaded _idealcash-qt_ file and left click on _properties_.

![Right click on the _idealcash-qt_ file and press on properties](https://i.imgur.com/pYmnC4d.jpg)

5. Left Click on the tab _Permissions_ and left click the execute box.

![Click on the tab _Permissions_ and left click the execute box](https://i.imgur.com/4XPsAfZ.png)

6. Click on _Execute_, set it to _anyone_, left click OK.

![Click on Execute and click OK](https://i.imgur.com/DSAXnNT.png)

7. Left click the file _idealcash-qt_ and press _Execute_.

![Left click the file idealcash-qt](https://i.imgur.com/6IhWaeJ.png)

### Now the wallet should open, close the wallet now as we need to import the config and the wallet.dat.
### If you don't have an existing IdealCash wallet skip step 16-20.

8. Left click view and left click on _Show Hidden_.

![Left click view and left click on Show Hidden](https://i.imgur.com/zePuITt.png)

9. Scroll up and left click on the folder _.idealcash_.

![Scroll up and click on .idealcash](https://i.imgur.com/3Ye3xSB.jpg)

10. Go to the browser, enter IdealCash URL: [www.idealcash.io/downloads](www.idealcash.io/downloads)

Left click on the green button on the website called: _Wallet Config File Download_, when finished downloading, left click on the arrow at the bottom and then click _show_ in folder.

![Go to the browser, enter idealcash url, click on download config, click on the arrow at the bottom then click show in folder](https://i.imgur.com/3U2NCmB.png)

11. Now _Downloads_ folder has opened, right mouse on _IdealCashconf.zip_ and then left click on _Extract Here_.
![Open Downloads, right mouse on idealcashconf.zip and then Extract Here](https://i.imgur.com/6l9R2k1.jpg)

12. Right click the new _IdealCash.conf_ and left click _Copy_.
![Right Click IdealCash.conf and press copy](https://i.imgur.com/lT6EIHe.jpg)

13. Open _.idealcash_ folder again, right click in the white area, left click _Paste_.
![Open .idealcash folder again, right click in the white area and paste the config file.](https://i.imgur.com/bC8kCZD.jpg)

14. Right click the new _IdealCash.conf_ and left click _Rename_.
![Right click IdealCash.conf and click rename](https://i.imgur.com/SCnQhsn.jpg)

15. Rename the file to _idealcash.conf_ and press _OK_.
![Rename the file to idealcash.conf and press _OK_.](https://i.imgur.com/z8hFlPT.jpg)

16. Go to the Windows pc and insert a usb stick, after that go to _explorer_, enter `%appdata%` in the path box and press enter.
![Go to the windows pc and insert a usb stick, after that go to My computer and enter `%appdata%` in the path box.](https://i.imgur.com/O3iZOsC.jpg)
![demo](https://i.gyazo.com/0e00ff8b0415b7d94cff9bd006cd251a.gif)

16.5 Left click the _IdealCash_ folder in _AppData_.
![Click the Idealcash wallet folder](https://i.imgur.com/V6wcD4Z.png)

17. Right click wallet.dat, then _Copy to_ and left press the usb stick.
![Right click wallet.dat, then copy to and left press the usb stick.](https://i.gyazo.com/419071c2e37d6b011cf7edb675621dc8.gif)

18. Go back to the Raspberry, insert the usb stick, find the usb stick on the left, left click the usb stick.
![Go to the .idealcash folder and paste the wallet.dat](https://i.imgur.com/ANOpInx.jpg)

18.5 Now right click the wallet.dat, left click _Copy_, go back to the folder called _.idealcash_, Right mouse click in the white area and left click _Paste_.

19. Go back to the _Downloads folder_, right click _idealcash-qt_ and click _copy_.
![Go back to the **Download** folder, right click idealcash-qt and click copy.](https://i.imgur.com/l15JOzD.jpg)

20. Left click on the _Desktop_ folder, right click in the folder and click _paste_.
![Left click on the desktop folder, right click in the folder and click paste](https://i.imgur.com/3664nyy.png)
***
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
