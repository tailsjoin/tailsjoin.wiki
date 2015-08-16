#Detailed Guide For Minimal Setup

##Step One: Starting Tails

####A. You must start Tails with "Yes" for "More options" (persistence is optional).

![](http://s12.postimg.org/ihdervpu5/1_more_options.png)

####B. Set an administrator password.

![](http://s13.postimg.org/w9nvl0szb/2_adminpass.png)

##Step Two: Get The Code/Verify

####A. Open a terminal and run this code: `git clone https://github.com/tailsjoin/tailsjoin`

![](https://infotomb.com/s9fj9.png)

####B. Receive my signing key: `gpg --recv-keys 44C5398EA821BB41A0C070521B9184DF9E117718`

![](https://infotomb.com/1r8g8.png)

####C. Enter directory: `cd tailsjoin/`

![](https://infotomb.com/379qc.png)

####D. Verify script: `gpg --verify tailsjoin.sh.asc tailsjoin.sh`

![](https://infotomb.com/6azsn.png)

##Step Three: Run Script

####A. Run: `./tailsjoin.sh`

![](https://infotomb.com/gwcak.png)

####B. Follow instructions of script. You will be prompted for the admin password from Step One multiple times.

![](https://infotomb.com/wlrrl.png)

####C. End of script.

![](http://s12.postimg.org/6j1ow7wy5/10_finish_script.png)

##Step Four: Generate A JoinMarket Wallet

####A. Enter joinmarket folder: `cd ../joinmarket`

![](http://s18.postimg.org/5s6cgpfax/11_cd_joinmarket.png)

####B. Generate a new wallet: `python wallet-tool.py generate`

![](http://s28.postimg.org/ktszlbc31/12_gen_wallet.png)

####C. **BACKUP YOUR SEED!!** **BACKUP YOUR SEED!!** **BACKUP YOUR SEED!!** **BACKUP YOUR SEED!!**

##Step Five: Fund JoinMarket Wallet

####A. List addresses in JoinMarket wallet: `torify python wallet-tool.py <wallet_file>`

![](http://s4.postimg.org/y34pwopi5/13_initial_list_addys.png)

####B. Fund the first address in the list (`m/0/0/0/000`). Wait for one confirmation (check an online block explorer), and then run the last command again: `torify python wallet-tool.py <wallet_file>`

![](http://s30.postimg.org/4rez43201/14_first_addy_funded.png)

##Step Six: Send Payment

####A. Send payment command: `torify python sendpayment.py <options> <wallet_file> <amount_satoshis> <destination_address>`

![](http://s14.postimg.org/kv9cxyr7x/17_send_payment.jpg)

* `<options>` - In this example I used the options `-N 5` and `-f 20000`.

    `-N 5` - Send with 5 makers for added privacy. Default without the option added is 2.

    `-f 20000` - Double miner fee because this is a larger transaction.

* `<amount_satoshis>` - In this example I used `1000000`. That is .01 BTC.

####B. Check fees carefully before accepting.

![](https://infotomb.com/jxk1b.png)

####C. Successful transaction!

![](http://s11.postimg.org/ivsr6a1xv/17_sent_payment.png)

* Check out the transaction: `bd1a795f4899e01ac0ab6093f383fd5a63237ca4192c8bb89d42b5db1d9f39fd`