General contract info: https://duckduckgo.com/?q=cosmwasm+contracts

## Deploy the cw20_base contract
- Relevant for [Aplikigo-1 - Phase 3 - Task 1](https://github.com/regen-network/testnets/tree/master/aplikigo-1/tasks/phase-3/task-1).
- [guide by PoSFreak / matsuro-hadouken](https://github.com/regen-network/testnets/pull/866)
- [guide by begreen / gotjoshua](https://github.com/regen-network/testnets/pull/869)

### Understand the contract
- Where do you get this information Douglas ?

- It's not userfriendly, I look at the contract repo. Specifically: cosmwasm-plus/contracts/cw20-base/schema.   handle_msg.json describes the transaction messages. query_msg.json describes all queries.

### See balances
- is there a way to see a balance of our new tokens?
- `regen q wasm contract-state smart <contract-address> '{"balance":{"address": "<your address>"}}'`
- as long as you can find a successful tx via `regen q tx <hash>` everything is fine. It seems the explorer wasn't built to show contract txs

### Allowance
(copied from Discord chat)
- Anyone manage transfer_from or burn_from
    - I'm getting failed to execute message; message index: 0: No allowance for this account
    - Syntax looks very direct, but something I'm don't wrong 
transferFrom: (owner: string, recipient: string, amount: string) => Promise<string>

- Yes I was able to do it. You have to set an allowance first with:
    - {"increase_allowance":{"amount": "15", "spender":"<account address that will be able to use your funds>"}}

- To check allowance:
    - regen q wasm contract-state smart <contract-addr> '{"allowance":{"owner": "regen:16nygkla7ylywp6z6dacwt48tn6x5ujew03xjju", "spender": "regen:1klj7vhnk5rsln587uv8v59euqwd3ng055gy67a"}}'

- could you please provide full command for increasing allowance

- regen tx wasm execute <contract address> '{"increase_allowance":{"amount": "1500", "spender":"<account address that is granted the allowance>"}}' --from <token-owner> --chain-id aplikigo-1 --gas-prices 0.025utree

### Sending
Ah yes, recipient is the account you want to transfer to.  Then you have to sign the tx as the spender. The spender is allowed to use a certain amount of owner's tokens.
regen tx wasm execute "$CONTRACT_ADDRESS" '{"transfer_from": {"owner": "regen:1ky56h2ndwrgcxxr3s3g4uzseaj2mhthznheqhw", "recipient": "<account-that-should-receive-tokens>", "amount": "1"}}  --from regen:15gf7yh8p3pg8s2nn07avx7wuhx85zquglh65wf

Ok, lesson learned, to make --from input visible it needs to be funded first. Just transfer tokens doesn't make address visible.

regen tx wasm execute "$CONTRACT_ADDRESS" '{"transfer_from": {"owner": "regen:1ky56h2ndwrgcxxr3s3g4uzseaj2mhthznheqhw", "recipient": "regen:15gf7yh8p3pg8s2nn07avx7wuhx85zquglh65wf", "amount": "10"}}' \
  --from "regen:15gf7yh8p3pg8s2nn07avx7wuhx85zquglh65wf" \
  --chain-id "aplikigo-1" \
  --memo "PoSFreak" \
  --fees="2000000utree" \
  --gas="10000000" -y \
  --node "$NODE"

this is long story :smile: You need to be sure no one of this keys are same, all keys need to be funded already.
Also allowance need to be set which is -eq or -gt send amount.

### Create a custom message in a contract and deploy it
The only person who achieved this and provided documentation was Douglas, [here are his notes](https://github.com/BlockscapeNetwork/aplikigo-diary/tree/master/phase-3).

## Deploy custom contract
- [notes from gotjoshua](https://github.com/regen-network/testnets/pull/926)


## Deploy ibc contract
The `v0.6.2` of `regen-ledger` used on this testnet is not capable of handling IBC contracts. For details, see [this pull request](https://github.com/CosmWasm/cosmwasm/issues/826). Attempting to store the contract gives this error:
```
failed to execute message; message index: 0:
Error calling the VM: Error during static Wasm validation:
Wasm contract doesn't have required export:
\"cosmwasm_vm_version_4\".
Exports required by VM: [\"cosmwasm_vm_version_4\",
\"query\", \"init\", \"handle\", \"allocate\", \"deallocate\"].
Contract version too old for this VM?: create wasm contract failed"
```
This will be compatible with later versions of `regen-ledger`, and you can read more about IBC contracts here:
- https://medium.com/confio/a-peek-at-multi-chain-contracts-93cde6875cf5
- https://github.com/cosmos/ics/blob/master/ibc/4_IBC_USECASES.md#multichain-contracts
- To actually implement IBC contracts, you have to deploy `ibc-reflect` and `reflect` on one chain, and `ibc-reflect-send` on another chain. See details in the [cosmwasm repo](https://github.com/CosmWasm/cosmwasm/tree/main/contracts).

## Errors
### Code 19
root@Regen:~/cosmwasm-plus# regen tx wasm store artifacts/cw20_base.wasm --chain-id aplikigo-1 --from dunker232 --fees 40000utree --gas 1500000 -y --offline --account-number 11601 --sequence 7
Enter keyring passphrase:
{"height":"0","txhash":"C2642A637B9440E0E5DE8CBE1BA42566658CC8BED26D58A45F60E1119A7F9901","codespace":"sdk","code":19,"data":"","raw_log":"","logs":[],"info":"","gas_wanted":"0","gas_used":"0","tx":null,"timestamp":""}

Code 19 means the tx is already in the mempool of your node. When it is in the mempool it means that its not included in a block yet.  If it is not included yet, I doubt it will ever be,  The only way to clear the mempool ist to restart your node I think.