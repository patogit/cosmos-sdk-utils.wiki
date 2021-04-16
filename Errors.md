All errors can be found here: https://github.com/cosmos/cosmos-sdk/blob/f2ee972e31e00eb5604b613f50255f848dfe61c0/types/errors/errors.go

## ERR Error with msg err="error part set unexpected index"
reported by KingSuper

## Error: json: cannot unmarshal object into Go value of type []uint8: tx parse error
When does this happen: Creating an offline tx with sign-batch.

## attempting state sync 
Feb 26 03:50:56 regen-factory cosmovisor[11571]: Error: failed to start state sync: failed to set up light client state provider: light block not found. Tried to replace primary but: no witnesses connected. please reset light client

When does this happen: On a new node with new keys, enabled state sync and set fast sync to v2, started cosmovisor/regen.

## regen.service: Main process exited, code=exited, status=2/INVALIDARGUMENT
- Occurs in logs of a node that shuts down every minute. Previous line in logs ends with `[...]/app/regen/main.go:12 +0x2a`
- reported by aliefaisala 2021-02-28

## Error: rpc error: code = InvalidArgument desc = account sequence mismatch, expected 14, got 13: incorrect account sequence: invalid request
Account sequence mismatch could be caused by attempting offline transactions. Maybe it could be caused by using certain wallets (unconfirmed) and surely there are other causes too (like what?). One way to solve this is by erasing everthing!!!! Warning!!! If you do this, all the block history will be erased, and your validator will have to sync from block height 0 -- this can take about 20 minutes for each day of chain history. To erase all that history:
```
sudo systemctl stop regen
regen unsafe-reset-all
sudo systemctl start regen
```