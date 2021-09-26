**Get a Linux Server Install Ubuntu (18.04) or  Centos VPS (Min 4GB RAM is recommended)  **
1. Connect your VPS with [SmarTTY](https://sysprogs.com/SmarTTY/) or [PuTTY](https://www.putty.org/) or Other SSH client

2. Install GSA Wallet (Linux Link) :
` wget https://github.com/globalsmartasset/GSAcoin/releases/download/5.0.0.1/Linux.zip `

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


8. Configure File (globalsmartasset.conf)  : 
` mkdir ~/.globalsmartasset `
then, 
`touch ~/.globalsmartasset/globalsmartasset.conf`


9.  Now Write file With Your Favorite  Editor **** 

`rpcuser=******` 
`rpcpassword=**************`

* addnode=95.182.71.162	
* addnode=147.182.210.23
* addnode=147.182.232.240
* addnode=147.182.228.5	
* addnode=167.99.223.120	
* addnode=147.182.208.180
* addnode=104.238.185.199
* addnode=149.28.152.252
* addnode=172.105.16.13
* addnode=63.210.148.28
* addnode=85.159.208.239
* addnode=155.138.196.140
* addnode=66.42.80.247
* addnode=45.79.103.202
* addnode=45.76.117.60
* addnode=139.180.203.94
* addnode=78.141.212.192
* addnode=23.92.16.34
* addnode=217.69.11.2
* addnode=78.141.202.48
* addnode=139.180.218.229
* addnode=91.73.42.126
* addnode=91.73.121.184
* addnode=195.201.104.229
* addnode=45.79.212.140
* addnode=172.105.67.109


10. Run the daemon : 
`gsad -daemon`

11. Check info 
`gsa-cli getinfo`