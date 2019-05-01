[Check max data size and ILP address length #37](https://github.com/emschwartz/interledger-rs/issues/37)

## Learn Rust
[Rustの日本語ドキュメント](https://doc.rust-jp.rs/)
- [x] Variable and Mutability
- [x] Types
- [x] Flow Control
- [x] Ownership
- [x] Struct
- [x] Enum
- [x] Module System
- [x] Collection
  - [x] Vec
  - [x] String
  - [x] HashMap
- [x] Error
  - [x] panic!
  - [x] Result
  - [x] ? (delegating error)
- [x] Generic, Trait, Lifetime
- [x] Closure (move, Fn, FnMut, FnOnce, Cacher)
- [x] Iterator (zip, map, filter, sum, skip, collect, into_iter, iter_mut)
- [x] Cargo
- [x] Smart Pointer
- [x] Concurrency
- [x] OOP
- [x] Patterns and Matchings
- [x] Advanced Features
- [x] How to add a GitHub project crates as a dependency
  - [rustでgithub上のクレートを依存関係に指定する](https://qiita.com/kanna/items/be3d4deaa1d6ab13db26)

## Learn Futures
- [ ] What is Futures for?
- [ ] What does it offer?

## Learn Tokio
- [ ] What is Tokio for?
- [ ] What does it offer?

## Learn specs
- [x] [InterledgerProtocol.asn](https://github.com/interledger/rfcs/blob/master/asn1/InterledgerProtocol.asn)
- [x] [InterledgerTypes.asn](https://github.com/interledger/rfcs/blob/master/asn1/InterledgerTypes.asn)

## interledger-rs reading
- [ ] Where is the connection?
  - [interledger-btp/src/server.rs](https://github.com/emschwartz/interledger-rs/blob/es-summit-demo/crates/interledger-btp/src/server.rs)
- [ ] Where is the stream?

## Fix
- [ ] Implementation
  - [interledger-btp/src/server.rs#L53](https://github.com/emschwartz/interledger-rs/blob/es-summit-demo/crates/interledger-btp/src/server.rs#L53)
  - [interledger-http/src/server.rs#L95](https://github.com/emschwartz/interledger-rs/blob/es-summit-demo/crates/interledger-http/src/server.rs#L95)
- [ ] Unit tests

## Memo
- [hyper](https://github.com/hyperium/hyper)
- https://github.com/coilhq/interledger-relay/blob/master/crates/interledger-relay/src/combinators/limit_stream.rs
  - Can't use it because interledger_relay::combinators is a private module
- tokio
  - [tokio site](https://tokio.rs/)
  - [tokio docs](https://tokio.rs/docs/overview/)
- future
  - [futures site](https://rust-lang-nursery.github.io/futures-rs/)
  - [futures docs](https://docs.rs/futures/)