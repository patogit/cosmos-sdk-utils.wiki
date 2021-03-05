## How can I use the command line to learn more?
Add `--help` to any command you want to learn about. For example, `regen tx bank --help`.

## How can I set up a new node?
There are various guides:
- testnet official instructions (but it's better to use cosmovisor)
- [patogit's instructions and scripts](https://github.com/patogit/cosmos-sdk-utils/tree/main/scripts-that-work) to setup a node with cosmovisor
- [swidnikk's instructions and scripts](https://github.com/swidnikk/regen-utils#getting-started) for setting up a node on Amazon Web Service (AWS). Scripts for `regen` and for `cosmovisor` and more.
- Once you have installed and configured the software, there are three ways to sync up to the current block height of the network:
  1. start `regen` and wait a few hours or a few days while it downloads all the blocks. At least with `fast sync` enabled in `config.toml` you will download the blocks in parallel.
  2. download a backup and use it (on the Regen validator Discord channel, search for messages from Douglas and the word `backup`). For this:
      - <1> use a web browser to check what the latest backup is at http://135.181.32.203:8080/
      - <2> `cd ~/.regen && wget http://135.181.32.203:8080/data-<latest-block-height>.zip` (replace latest-block-height with result from step 1.
      - <3> `sudo systemctl stop cosmovisor` (or `stop regen` if you're not using cosmovisor)
      - <4> backup your current data dir (~/.regen/data) : `mv ~/.regen/data ~/.regen/data-backup`
      - <5> `regen unsafe-reset-all` (this step is optional, but if you had errors, this might fix things)
      - <6> `cd ~/.regen && unzip <backup.zip>`
      - <7> `sudo systemctl start cosmovisor` 
  3. use `state sync` to skip all the previous blocks and jump directly to the current block height. This has not worked yet on the aplikigo-1 testnet.

## How can I migrate my validator to a different server while keeping the same validator address?

## What are some ways to handle my keys?
- etch the mnemonic on a piece of titanium and put it in a safe place
- use a password manager, like KeePassXC
- more ways?

## How can I set my PATH to include the correct `regen` after installing `cosmovisor`?
```
echo "export PATH=/home/$USER/.regen/cosmovisor/current/bin:\$PATH" >> ~/.profile
. /home/$USER/.profile
rm $GOBIN/regen
which regen
```

## How can I change the moniker name (without changing the address and keys)?

## How can I recover my keys?
Use the mnemonic: `regen keys add <key-name> --recover`.

## How can I recover my keys if the server was erased and I don't know the mnemonic?
You cannot recover those keys, they are gone forever.

## How can I recover keyring passphrase?

## How can I prepare for an upgrade when I have cosmovisor running already?
Here's an example of how to upgrade to v0.6.2 on the `aplikigo-1` Regen Network testnet:
- `mkdir -p ${HOME}/.regen/cosmovisor/upgrades/Mau/bin && cd $GOPATH/src/github.com/regen-network/regen-ledger && git fetch && git checkout v0.6.2 && EXPERIMENTAL=true make build && mv build/regen ${HOME}/.regen/cosmovisor/upgrades/Mau/bin`

## If I want to run my node in another machine what files do I need backup？ (migrate)
priv_validator_key.json and node_key.json

## How can I vote on a proposal?
regen tx gov vote 5 yes --from YOUR_ADDRESS --chain-id aplikigo-1 --gas auto --fees=5000utree

## How can I print a list of who signed a block, ordered by time of signature?
`regen query block 286620 | jq '.block.last_commit.signatures | sort_by(.timestamp) | to_entries | map({sig:.value, index:.key})'`

# Not yet sorted

is there any way to see the node version besides the regen version?
maybe there is telemetry?

How can docker be used to run a validator node? What are the reasons and disadvantages?

How can I put more than 5k tx in a single block?

How can I put more than 5k messages in a single tx?

Where is a script to do both of those things?

What sequence of commands will build an transaction with multiple messages in a single transaction and then broadcast it in a single block? Something like regen tx bank send --offline --generate-only | regen tx sign - --offline | regen tx encode - --offline | regen tx broadcast - --broadcast-mode block but with more variables and maybe a loop in there somewhere.

What does each type of --broadcast-mode do? (sync, async, block) (I see that block works the best right now but async supposedly allows multiple tx in a single block)

What flags actually apply to each command? (the regen tx broadcast --help page, for example, has a bunch of flags that I think probably don't apply)

How can I find out the account number and sequence number for my address? regen query account

When does it make sense to use the different --sign-modes?

How can I make the transaction go with a single command, without having to type in my keyring passphrase? echo | regen tx bank ....

What are some examples of when we might use sign and when sign-batch?

What would happen if I make 5k wallets on a single node and then run a tx send from each wallet to itself? (I think @gotjoshua tried to do this)

What are the mempool settings? How can I see them? How can I change them?

What limits the number of tx my validator will process in a single block? How can I change that?

What are other projects using Cosmos SDK that already have documentation about these things or other stuff? Akash, Kava, Terra, EthereumBridge. https://github.com/lightiv/SkyNet/wiki , https://github.com/enigmampc/EthereumBridge/commit/d15310c11c5951282536d6a07bb247a0b32983f7, https://medium.com/kava-labs/guide-to-joining-the-kava-testnet-9e697d381e07, https://github.com/terra-project/terra.js/wiki/Transactions

How can we use golang to construct a block?

What are different ways to classify nodes? What are types of node in each class?

What happened with that alternative TxClient interface? Can I use it? Does it require building a new regen binary?

In production, when might offline block construction be useful?