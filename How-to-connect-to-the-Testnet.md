# How to join testnet
## Step 1. Change your HDDcoin root Directory
If you are on linux run `export HDDCOIN_ROOT="~/.hddcoin/testnet"`. If you are on windows go to Environment Variables as seen below. Then add a USER variable like the one also shown below.

***

![Environment Variables ](https://i.ibb.co/fNjkjj3/env-screenshot.png)  ![HDDCOIN_ROOT ENV variable ](https://i.ibb.co/HN64Kxy/edit-user-variable.png)

## Step 2. Run `hddcoin init`
## Step 3. Run `hddcoin configure --testnet true`. 
This will make your client automatically select the currently active testnet 
## Step 4. Create a directory named db in the new root directory.
Once in the directory you can run `mkdir db` and `cd db` respectively on linux or just make the folder on windows and go into it.
## Step 5. Download the Official Testnet DB
For linux users `wget https://download.hddcoin.org/testnet7/blockchain_v1_testnet7.sqlite` while in the directory. Windows users can just download it normally and move it to the db folder.
## Step 6. Starting your node and Getting Peers
Both windows and linux users need to run `hddcoin keys generate` if you don't have keys already. Then you need to start your node by running `hddcoin start farmer`. Once your node is started run `hddcoin show -a testnet-node.hddcoin.org:38444` Then Finally run `hddcoin wallet show` And state that you don't have a backup
## Step 7. (Optional) Getting funds.
Go to [HDDcoin testnet faucet](https://hddcoin-faucet.com/testnet) and input your address. If it sends you to the main page that means it worked. (You will see it once you are all synced)
Should it some how reject your request, just paste your THDD address in #testnet and ask for a few byte's.

# What to do if  your having trouble with setting up testnet.
###  Join Our [Keybase](https://keybase.io/team/hddcoin_network.public) And join the #testnet channel for support