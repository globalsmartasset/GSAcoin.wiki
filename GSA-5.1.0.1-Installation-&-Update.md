**Installation Instruction for For Ubuntu 18.4 or higher. (Min 4GB RAM is recommended)**
==========================================================================================
1. Connect your VPS with [SmarTTY](https://sysprogs.com/SmarTTY/) or [PuTTY](https://www.putty.org/) or Other SSH client

2. Install GSA Wallet (Linux Link) :
` wget https://github.com/globalsmartasset/GSAcoin/releases/download/5.1.0.1/Linux.zip `

3. Install unzip package :
`apt install unzip -y`
or, 
`yum install unzip -y`


4. Unzip File : 
`unzip Linux.zip`


5. Permission Your Wallet : 
`chmod +x LIN/bin/*`


6. Move your binary into bin folder : 
`mv LIN/bin/* /usr/local/bin`


7. Remove Installation files : 
`rm -rf LIN*`


8. Create directory  : 
` mkdir ~/.globalsmartasset `
then, 
`touch ~/.globalsmartasset/globalsmartasset.conf`


9.  Configure "globalsmartasset.conf" file (find "globalsmartasset" folder). [Set rpcuser, rpcpassword and Addnode]

`rpcuser=******` 
`rpcpassword=**************`

* addnode=139.180.203.94
* addnode=139.180.218.229
* addnode=78.141.212.192
* addnode=78.141.212.192
* addnode=217.69.11.2
* addnode=45.76.117.60
* addnode=78.141.202.48
* addnode=66.42.80.247
* addnode=23.239.22.254
* addnode=74.207.231.98
* addnode=96.126.107.66
* addnode=45.33.121.253
* addnode=159.65.244.155
* addnode=137.184.20.107
* addnode=143.198.50.82
* addnode=144.126.220.159
* addnode=107.155.116.238
* addnode=107.155.108.42
* addnode=107.155.108.109
* addnode=23.227.167.35
* addnode=23.227.167.217
* addnode=23.92.65.68
* addnode=23.92.65.142
* addnode=23.92.65.200
* addnode=23.92.65.238
* addnode=104.251.211.21
* addnode=104.237.1.215
* addnode=104.237.1.221


10. Run the daemon : 
`gsad -daemon -resync`

11. Check info 
`gsa-cli getinfo`

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


**Installation Instruction for For Ubuntu 20 or higher.**
==========================================================================================


Step 1 : Download updated Wallet GSA 5.1.0.1:
`git clone https://www.github.com/globalsmartasset/GSAcoin GSA`

Step 2 : Install From Source & install :
`sh build_linux.sh`

Step 3 : Create directory  : 
` mkdir ~/.globalsmartasset `
then, 
`touch ~/.globalsmartasset/globalsmartasset.conf`

Step 4 : Configure "globalsmartasset.conf" file (find "globalsmartasset" folder). [Set rpcuser, rpcpassword and Addnode]

`rpcuser=******` 
`rpcpassword=**************`

* addnode=139.180.203.94
* addnode=139.180.218.229
* addnode=78.141.212.192
* addnode=78.141.212.192
* addnode=217.69.11.2
* addnode=45.76.117.60
* addnode=78.141.202.48
* addnode=66.42.80.247
* addnode=23.239.22.254
* addnode=74.207.231.98
* addnode=96.126.107.66
* addnode=45.33.121.253
* addnode=159.65.244.155
* addnode=137.184.20.107
* addnode=143.198.50.82
* addnode=144.126.220.159
* addnode=107.155.116.238
* addnode=107.155.108.42
* addnode=107.155.108.109
* addnode=23.227.167.35
* addnode=23.227.167.217
* addnode=23.92.65.68
* addnode=23.92.65.142
* addnode=23.92.65.200
* addnode=23.92.65.238
* addnode=104.251.211.21
* addnode=104.237.1.215
* addnode=104.237.1.221

Step 5 : Run the daemon :  `gsad -daemon -resync`

Step 6. Check info `gsa-cli getinfo`


||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


**For updating your current wallet version, please follow these instructions.** [Update to 5.1.0.1 (Release 29 Dec 2023)](https://github.com/globalsmartasset/GSAcoin/wiki/GSA-5.1.0.1-%E2%80%90-Wallet-update)
==========================================================================================
