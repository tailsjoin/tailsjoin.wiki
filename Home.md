###What is Tailsjoin?

[Tailsjoin.sh](https://github.com/tailsjoin/tailsjoin/blob/master/tailsjoin.sh) is a script to install the crypto dependencies (libsodium) and upgrade numpy (1.6 > 1.9.2) automatically in Tails to be able to use JoinMarket for CoinJoin transactions. This script is for a minimal setup that will use blockr.io for blockchain lookups. I also wrote a [guide](https://github.com/tailsjoin/tailsjoin/wiki/Send-Payment-Guide) to get users started on Tails.

[Tailsjoincore.sh](https://github.com/tailsjoin/tailsjoin/blob/master/tailsjoincore.sh) is a script to download Bitcoin core, verify the integrity of the file, and install JoinMarket and it's dependencies in Tails. This option offers more privacy, control, options, and ease of use. It is also the [best practice](https://github.com/chris-belcher/joinmarket/wiki/Running-JoinMarket-with-Bitcoin-Core-full-node). This script requires that you have enough space, either locally or on external media, to store the entire blockchain (60GB~).

###What is JoinMarket?

https://github.com/chris-belcher/joinmarket

JoinMarket is open source, decentralized, cryptographically secure smart
contracts that allows for obfuscated bitcoin transactions using [CoinJoin](https://en.bitcoin.it/wiki/CoinJoin)
at an extremely small fee.

For you JoinMarket is an alternative to tumbling at a small fraction of
the cost with no risk of losing your bitcoins, ever (barring malware or
human error).

###How JoinMarket Works (the basics):

There are two different types of participants.

1.    Maker - A person holding bitcoin. A makers bot (ran with the 
`yield-generator.py` script) waits in "the pit" which is an irc channel
on [cyberguerillas](https://www.cyberguerrilla.org) irc server (available
as a hidden service). A makers bot simply sits and waits for a person
that would like to send an obfuscated payment.

    You can see a list of makers, their asking fee, and the min/max btc they
have available for transactions [here](http://bitcoin-p2pool.com/joinmarket_orderbook.html).

2.    Taker - A person wishing to send funds to a bitcoin address in an
obfuscated way (by using the `sendpayment.py` script).

There are three main scripts that I will briefly describe:
`wallet-tool.py`, `sendpayment.py`, and `yieldgenerator.py`.

* Wallet Tool - Generates a 12 word (bip32) seed and encrypts it
with a passphrase. The seed can be used to recreate addresses and private
keys just as with electrum. **YOU WILL ONLY EVER SEND TO ADDRESSES
GENERATED WITH THIS SEED OR ANOTHER ADDRESS THAT YOU CHOOSE.** 

*This is why you can never lose your funds. They're always in your
addresses and you always have the seed/private keys so addresses can be
easily imported/swept into other clients if need be.*

* Send Payment Tool - Allows you to send funds from the wallet created
with the wallet tool with makers idleing in the pit. You can choose how
many participants per payment (default is 2). I suggest always using the
`-P` option as it allows you to manually pick the makers you will use
(explained in more detail [here](https://github.com/tailsjoin/tailsjoin/wiki/Send-Payment-Guide)).

* Yield Generator Tool - Allows persons holding bitcoin to fund their
JoinMarket wallet and allow the script to coordinates transactions for
them. You generate a small percentage per transaction. **This is also
a great way to earn money tumbling slowly over time!**

Payments are obfuscated using [CoinJoin](https://bitcointalk.org/index.php?topic=279249.0) transactions and end up looking like [this](https://blockchain.info/tx/b85a3b563474ca98ba1809460e61a50053899c21f9869afb6a3a6d4b4cb00b7c).

In that situation a taker wanted to send 1.0040495 bitcoins to a destination
address with three other participants to mask it. So one of those 
originating addresses, and one of those destinations was the taker, and
the rest were makers sending funds to their own address. Essentially
creating a situation where an outside viewer cannot tell which address
sent to which, only that they were all involved. 

At 04:13 UTC 2015/07/07, to make a transaction of 2 bitcoins with 3 makers
(same number as example above) would cost 29466 satoshis. **That is .0003
to send 2 btc with 3 other parties, .0014733%.**

All transactions are automated, all communication of the bots involved is
done encrypted by private message, and your script will always check that the
transaction is correct before signing/pushing it. The worst thing that
could ever happen here is that one of the parties involves screws up the
transaction and you reject it and start over. I've only seen this happen
from unresponsive (timed out) bots. The reputation system will fix this.

At the moment, JoinMarket works on Windows, and Linux (including Tails!).
This project is still young (about 7 months), and is still being heavily
developed. There is a tumbler script already included, but it hiccups if
a makers bot becomes unresponsive, and you may have to run it again. The
reputation system will fix this.

###Some things still to come:

* Electrum plugin

* Bitcoin core plugin

* Support for multisig addresses

* A reputation system for makers

* Further decentralization by adding more irc servers

* Switching to Peter Todds bitcoin library

---

JoinMarket Github: https://github.com/chris-belcher/joinmarket

Subreddit: www.reddit.com/r/joinmarket

Twitter: www.twitter.com/joinmarket

JoinMarket Wiki: https://github.com/chris-belcher/joinmarket/wiki

IRC Channel: https://webchat.freenode.net/?channels=%23joinmarket

Bitcointalk thread: https://bitcointalk.org/index.php?topic=919116.msg10096563 