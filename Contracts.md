General contract info: https://duckduckgo.com/?q=cosmwasm+contracts

## Deploy contract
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


## Deploy ecocredit contract

## Deploy custom contract

## Deploy ibc contract
- https://medium.com/confio/a-peek-at-multi-chain-contracts-93cde6875cf5
- https://github.com/cosmos/ics/blob/master/ibc/4_IBC_USECASES.md#multichain-contracts

