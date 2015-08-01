##[JoinMarket](https://github.com/chris-belcher/joinmarket) Send Payment Guide For [Tails](https://tails.boum.org)

This guide is written to walk you through possibly the simplest use case for JoinMarket/CoinJoin: someone has purchased bitcoin from somewhere, and they would like the way they spend it to remain private while using the Tails live operating system. 

This guide is for use after running the `tailsjoin.sh` script successfully. Instructions for that can be found [here](https://github.com/tailsjoin/tailsjoin/blob/master/README.md). More detailed information on general use of these scripts can be found in the JoinMarket [wiki](https://github.com/chris-belcher/joinmarket/wiki).

####Step One

Enter the joinmarket directory and generate a new wallet. You will be given a 12 word seed. Keep it because it can restore all of your addresses and private keys. Next you will have to choose a password and a name for this wallet file. Consider using keepassx with persistent storage for you passwords on Tails.

    cd joinmarket
    python wallet-tool.py generate

####Step Two

Now that we have generated a new wallet, encrypted it with a password, and backed up our seed lets see our address. Any time you see `<wallet_file>` you will enter your wallet file name. This command has to be prefaced with `torify` because your balances are also being checked with blockr.io and Tails will not allow outgoing traffic without tor.

    torify python wallet-tool.py <wallet_file>

####Step Three

We are going to fund the first address on the list, at `m/0/0/0/000`, with some bitcoin. This would be a great address to withdraw from an exchange to before making a purchase with your bitcoin. The wallet tool only checks for funds with at least one confirmation, so you will have to check with a block explorer until the first confirmation. 

####Send Funds

Now we can send some funds to wherever you'd like. If you have persistence enabled then maybe you want to do a CoinJoin to your Electrum wallet where you can let the funds sit until you're ready to spend them. Maybe you want to spend them right away and in that case you can go ahead and send them to the merchant, shop, etc.

Now we have some options that will be explained in greater detail in the JoinMarket wiki linked to above. For our case we will use a simple, but effective method. Again prefaced with `torify`.

    torify python sendpayment.py -P -N 4 <wallet_file> <amount_in_satoshis> <destination_address>
    
The `-P` flag allows us to choose our makers one at a time so we can evaluate their fee and miner fee contribution, the `-N 4` chooses 4 makers to coinjoin with.

* `<wallet_file>` - The name we chose for our wallet in step one.

* `<amount_in_satoshis>` - The amount you're sending. Remember to have 8 places after the decimal. Example: 1.0 BTC = 100000000

* `<destination_address>` - The bitcoin address that is to receive the funds.

---

That is the basics of sending a coinjoin payment using joinmarket. For improved privacy you could do repeated coinjoin transactions to your own addresses with random wait times in between, and then to your destination. There are some other useful options that I use which I will briefly explain now.

* Dump all used and new addresses, balances, and private keys.

`torify python -p wallet-tool.py <wallet_file> displayall`

* Dump seed from a wallet.

`python wallet-tool.py <wallet_file> showseed`
    
* Restore a wallet from seed.

`python wallet-tool.py restore`