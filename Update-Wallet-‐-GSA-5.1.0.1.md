**Get a Linux Server Install Ubuntu (18.04) or Centos VPS (Min 4GB RAM is recommended) **

Step 1. Connect your Existing GSA Core Wallet VPS with [SmarTTY](https://sysprogs.com/SmarTTY/) or [PuTTY](https://www.putty.org/) or Other SSH client

Step 2. Stop Wallet : `gsa-cli stop`

Step 3 : Download GSA 5.1.0.1 : command

`git clone https://www.github.com/globalsmartasset/GSAcoin GSA`

Step 4 : Install From Source & install : command

`cd GSA && sh build_linux.sh`

*** The update process might take around 40 to 45 minutes

Step 5 : Run the daemon : `gsad -daemon -resync`

Step 6 : Check info : `gsa-cli getinfo`

