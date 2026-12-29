# Cosmos IBC Denom Trace Calculator

Build and validate IBC denom traces from a path and base denom.

Builds a Cosmos IBC denom trace from a port/channel path plus base denom (for example transfer/channel-0/uatom) and computes the canonical ibc denom as ibc/ plus the uppercase SHA-256 hex of the trace, with hop count. It also validates the format of an existing ibc denom (ibc/ plus exactly 64 uppercase hex chars).

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 ibc_denom.py --path transfer/channel-0 --base-denom uatom
{
  "path": "transfer/channel-0",
  "base_denom": "uatom",
  "trace": "transfer/channel-0/uatom",
  "ibc_denom": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
  "hops": 1
}
```

## Limits

Trace hashing and format validation only; it does not query a chain to resolve a hash back to its trace.

## Get it

- **Payhip:** https://payhip.com/b/dbMgT ($8)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
