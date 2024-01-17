
# About

> "The Inquisition was a group of institutions within the Catholic Church whose aim was to combat heresy, conducting trials of suspected heretics." - https://en.wikipedia.org/wiki/Inquisition

This is a fork of bitcoin with the goal of making it easy to do a deep investigation of the value of proposed consensus (and to a lesser extent, relay policy) changes. To do so, we disable support of non-controlled chains (ie, mainnet and testnet; only leaving support for regtest and signet), [change the way activation works](https://github.com/ajtowns/binana/blob/master/2024/BIN-2024-0002.md), and aggressively merge proposed changes. To keep things relatively simple, we base changes on released versions of Bitcoin Core.

# Status

* 24.0
  * Setup:
    - [x] [Released upstream](https://github.com/bitcoin/bitcoin/milestone/54)
    - [x] Disable mainnet, testnet ([#13](https://github.com/bitcoin-inquisition/bitcoin/pull/13))
    - [x] Support Heretical-Deployments activation ([#16](https://github.com/bitcoin-inquisition/bitcoin/pull/16))
  * Soft forks:
    - [x] ANYPREVOUT / BIP 118 ([#18](https://github.com/bitcoin-inquisition/bitcoin/pull/18))
    - [x] CHECKTEMPLATEVERIFY / BIP 119 ([#17](https://github.com/bitcoin-inquisition/bitcoin/pull/17), [#25](https://github.com/bitcoin-inquisition/bitcoin/pull/25))
    - [ ] Annex ([#9](https://github.com/bitcoin-inquisition/bitcoin/pull/9))
    - [ ] OP_VAULT ([#21](https://github.com/bitcoin-inquisition/bitcoin/pull/21))
  * [[Relay Policies]]:
    - [ ] Annex data carrier ([#22](https://github.com/bitcoin-inquisition/bitcoin/pull/22))
    - [ ] Ephemeral Anchors ([#23](https://github.com/bitcoin-inquisition/bitcoin/issues/23))
    - [ ] Full RBF
    - [ ] Package relay ([#11](https://github.com/bitcoin-inquisition/bitcoin/issues/11))
    - [ ] Small transactions ([bitcoin#26265](https://github.com/bitcoin/bitcoin/pull/26265))

* 23.0
  * Setup:
    - [x] Disable mainnet, testnet ([#1](https://github.com/bitcoin-inquisition/bitcoin/pull/1))
    - [x] Support Heretical-Deployments activation ([#2](https://github.com/bitcoin-inquisition/bitcoin/pull/2))
    - [x] Report script flags in getdeploymentinfo ([#5](https://github.com/bitcoin-inquisition/bitcoin/pull/5))
    - [x] signet/miner updates ([#6](https://github.com/bitcoin-inquisition/bitcoin/pull/3), [#7](https://github.com/bitcoin-inquisition/bitcoin/pull/3))
  * Soft forks:
    - [x] ANYPREVOUT / BIP 118 ([#4](https://github.com/bitcoin-inquisition/bitcoin/pull/4))
    - [x] CHECKTEMPLATEVERIFY / BIP 119 ([#3](https://github.com/bitcoin-inquisition/bitcoin/pull/3), [#8](https://github.com/bitcoin-inquisition/bitcoin/pull/8))

"Expect the unexpected!"

![Our chief weapons are tweets, memes and mailing list posts!](https://user-images.githubusercontent.com/127186/171279878-fdbf933d-c7e2-40dd-b21b-1aabae3184e3.png)