## Basic policy
- Make a module of `echo.rs` in `interledger-service-util` crate
- Insert the service into [node.rs](https://github.com/emschwartz/interledger-rs/blob/c8baf4d8db35d5a4dc3468a0f5ebb11adf9bc95a/crates/interledger/src/node.rs#L183)

## Must-learn Specs 
- [ilp-prepare.ts](https://github.com/interledgerjs/ilp-connector/blob/master/src/controllers/ilp-prepare.ts)
- [echo.ts](https://github.com/interledgerjs/ilp-connector/blob/master/src/controllers/echo.ts)

### Brief Spec
- `echo` service responds to the address of the connector
  - a sender sends an ILP prepare packet
  - a receiver responds with a new ILP prepare packet to the sender
- the data section of the prepare ILP packet is like below:
  - `ECHOECHOECHOECHO`(16 bytes) + `UInt8` + `VarOctetString`(source address)
- throws error when the data size of ILP packet is less than 17 bytes
  - 17 bytes = `ECHOECHOECHOECHO` + `type`(0)
- throws error when the data does not start with `ECHOECHOECHOECHO`

### ILP Packet handling in `ilp-connector`
- `index.ts`
  - creates App and listen
- `app.ts`
  - `createApp` loads accounts from env or config, and adds it to `Accounts`
  - `listen`
    - `adminApi.listen()`
    - `backend.connect()`
    - `middlewareManager.setup()`
    - `accounts.loadIlpAddress()`
    - `accounts.connect()`
    - `middlewareManager.startup()`
- `middleware-manager.ts`
  - `constructor` adds `BUILTIN_MIDDLEWARES`
    - `error-handler`, `throughput`, etc...
    - `error-handler` is inserted first, and called first covering all the exceptions
  - `setup` adds plug-ins for each account, and sets up `Pipelines`
  - `startup` calls startup handlers of each account

## memo
- ![warning](images/ildcp-account-warning.png)