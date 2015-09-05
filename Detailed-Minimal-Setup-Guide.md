#Detailed Guide For Minimal Setup

---

#Step One: Starting Tails

####A. You must start Tails with "Yes" for "More options" (persistence is optional).

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/1_more-options.png)

####B. Set an administrator password.

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/2_adminpass.png)

#Step Two: Get The Code/Verify

####A. Open a terminal and run this code: `git clone https://github.com/tailsjoin/tailsjoin`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/3_git-clone-tailsjoin.png)

####B. Receive my signing key: `gpg --recv-keys 44C5398EA821BB41A0C070521B9184DF9E117718`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/5_recv-keys-tailsjoin.png)

####C. Enter directory: `cd tailsjoin/`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/6_cd-tailsjoin.png)

####D. Verify script: `gpg --verify tailsjoin.sh.asc tailsjoin.sh`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/7_verify.png)

#Step Three: Run Script

####A. Run: `./tailsjoin.sh`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/8_run.png)

####B. Follow instructions of script. You will be prompted for the admin password from Step One multiple times.

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/9_the-script.png)

####C. End of script.

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/10_finish-script.png)

#Step Four: Generate A JoinMarket Wallet

####A. Enter joinmarket folder: `cd ../joinmarket`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/11_cd-joinmarket.png)

####B. Generate a new wallet: `python wallet-tool.py generate`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/12_gen-wallet.png)

####C. **BACKUP YOUR SEED!!** **BACKUP YOUR SEED!!** **BACKUP YOUR SEED!!** **BACKUP YOUR SEED!!**

#Step Five: Fund JoinMarket Wallet

####A. List addresses in JoinMarket wallet: `torify python wallet-tool.py <wallet_file>`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/13_initial-list-addys.png)

####B. Fund the first address in the list (`m/0/0/0/000`). Wait for one confirmation (check an online block explorer), and then run the last command again: `torify python wallet-tool.py <wallet_file>`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/14_first-addy-funded.png)

#Step Six: Send Payment

####A. Send payment command: `torify python sendpayment.py <options> <wallet_file> <amount_satoshis> <destination_address>`

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/15_sendpayment-command.png)

+ `<options>` - In this example I used the options `-N 5` and `-f 20000`.

  - `-N 5` - Send with 5 makers for added privacy. Default without the option added is 2.

  - `-f 20000` - Double miner fee because this is a larger transaction.

* `<amount_satoshis>` - In this example I used `1000000`. That is .01 BTC.

####B. Check fees carefully before accepting.

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/16_check-orders.png)

####C. Successful transaction!

![](https://github.com/tailsjoin/tailsjoin-wiki-pics/blob/master/17_sent-payment.png)

* Check out the transaction I did in my example on a block explorer: `bd1a795f4899e01ac0ab6093f383fd5a63237ca4192c8bb89d42b5db1d9f39fd`