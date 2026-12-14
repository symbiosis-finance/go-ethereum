# Symbiosis fork: deviations from upstream

This fork changes upstream go-ethereum so that symbiosis clients can read the JSON-RPC responses of non-Ethereum chains. The commits named are those on v1.15.10, unless an entry says otherwise, and c504dfa6f carries them onto v1.17.11. Later commits on the v1.17 branch reshape the code of some entries; `git log v1.17.11.. -- <path>` lists them.

## Header Root optional

- Chain: Tron. The commit says "remove block/root field for Tron network".
- Code: `core/types` `Header.Root` moved to the first field, without the `stateRoot` tag or `gencodec:"required"`. `Header.UnmarshalJSON` (gen_header_json.go) no longer requires `stateRoot`, and reads Root from a `Root` key only. `Header.EncodeRLP` (gen_header_rlp.go) writes Root first. Both generated files are edited by hand.
- Commit: 9ecefac94.

## Hex quantities with leading zeros

- Chain: not recorded. The commit says only "trim left zeros from input".
- Code: `common/hexutil` `checkQuantity` holds one rule for every hex quantity (`Big`, `Uint64`, `Uint`, `U256`, `DecodeBig`, `DecodeUint64`): leading zeros are trimmed instead of returning `ErrLeadingZero`, and `0x` reads as zero instead of returning `ErrEmptyNumber`. It applies to the node's own RPC server too (`rpc` `BlockNumber`).
- Commit: c4bfdf0a0.

## V as a raw recovery id 0/1

- Chain: zkSync. It sends V as the recovery id 0 or 1, not 27 or 28.
- Code: `core/types` `recoveryID` (used by `recoverPlain`) subtracts 27 from V only when V is 27 or 28.
- Commits: 49d0b3c89 and 53940420a (both superseded; 13128db4b removed the `crypto.ValidateSignatureValues` part of 53940420a), 2a61f1d00 (the code that remains).

## Signature value check off

- Chain: L2s, none named. The commit says "l2 compatibility: remove v,r,s checks".
- Code: `core/types` `sanityCheckSignature` keeps the protection check; its V, R and S value check is removed.
- Commit: 57d1e0639.

## Foreign tx types decoded

- Chains: zkSync (chain ID 324), Arbitrum (42161), Arbitrum Nova (42170), Optimism (10). They send transaction types upstream does not know.
- Code: `core/types` `Transaction.UnmarshalJSON` decodes an unknown type as a `LegacyTx` with a zero signature, instead of returning `ErrTxTypeNotSupported`, so that `ChainId` and `From` do not panic. `ChainId` of such a tx is meaningless (upstream derives it from V = 0), not the chain ID the server sent. ethclient accepts such a tx as unsigned.
- Commits: c13038d1e, 1c1b30f06, 031cb6f7c, 21d98f8a3, a4cb51744 (a chain ID list, then dropped by 5499b78b4); the merge ff7ce1c7e gave it the present shape.

## Transaction.From and the server's sender

- Chain: not recorded.
- Code: `core/types` `Transaction.From` returns the cached sender, which ethclient sets from the server's `from` field. Without one it recovers the sender with `LatestSignerForChainID`, and returns the zero address when the chain ID is 0 or recovery fails.
- Commits: 2d7a210db, c774b42cf (fixed panics), 9154e24b2 (fixed a panic when the chain ID is 0).

## getBlock's empty uncle and tx list checks off

- Chains: Tron (uncles), Telos (transactions). The commits record no more than the chain.
- Code: `ethclient` `Client.getBlock` checks only the header-says-empty direction; the reverse checks, an empty list under a header that indicates uncles or transactions, are gone.
- Commits: 9ecefac94 (Tron), a41be47b9 (Telos).

## Call data sent as "data"

- Chain: Tron. It needs call data in `data`, not `input`.
- Code: `ethclient` and `ethclient/gethclient` `toCallArg` send `msg.Data` as `data` instead of `input`. This is the call object only; transaction objects are still read with `input` (`core/types` `txJSON`).
- Commit: ddb6175e8.

## ethclient/simulated Backend.WSEndpoint

- Chain: none. A test sets `WSPort` 0 and learns the port the kernel chose.
- Code: `ethclient/simulated` `Backend.WSEndpoint` returns the node's WebSocket RPC URL as bound.
- Commit: 81d24ed1f.

## rpc handler changes (RC-02)

- Chain: none. Cipheract audit RC-02 (relayer.v2): a method that returns only when its context ends blocked `handler.close` once the peer disconnected, and a failed response write left the peer waiting.
- Code: `rpc` `closingWriter` closes the connection when a response write fails. The close order is upstream's: v1.17.11 already cancels in-flight calls on disconnect in `clientConn.close` (upstream #35798), so the fork no longer reorders `handler.close`.
- Commits: 20ee3d880 on v1.15.10; on v1.17.11, 93de5a399 (the port), with its `handler.close` reorder and the HTTP wait of 95bf202ef taken back out.
