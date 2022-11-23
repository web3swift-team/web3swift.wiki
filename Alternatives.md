### List of alternatives.

There are several alternative open-source projects in the web3 & swift field. But our library is the most technologically advanced and adopted by community. 

[We are keep growing](https://star-history.t9t.io/#matter-labs/web3swift&Boilertalk/Web3.swift&MercuryProtocol/web3.swift&bankex/web3swift&argentlabs/web3.swift). 
Thank you for your support!

[![Star History Chart](https://api.star-history.com/svg?repos=matter-[labs/web3swift,Boilertalk/Web3.swift,MercuryProtocol/web3.swift,argentlabs/web3.swift&type=Date)](https://star-history.com/#matter-labs/web3swift&Boilertalk/Web3.swift&MercuryProtocol/web3.swift&argentlabs/web3.swift&Date)](https://star-history.com/#Boilertalk/Web3.swift&MercuryProtocol/web3.swift&argentlabs/web3.swift&web3swift-team/web3swift&Date)

1. 🚀 [web3swift (2.1.6)](https://github.com/matter-labs/web3swift) - **current repo 🚀**
   - __Web3 implementation in vanilla Swift for iOS ans macOS__
   - `pod 'web3swift'`
        - ✅ Swift implementation of [web3.js](https://github.com/ethereum/web3.js/) functionality :zap:
        - ✅ Interaction with remote node via JSON RPC :thought_balloon:
        - ✅ Local keystore management (`geth` compatible)
        - ✅ Smart-contract ABI parsing :book:
        - ✅ ABI deconding
        - ✅ Ethereum Name Service (ENS) support
        - ✅ Interactions (read/write to Smart contracts) :arrows_counterclockwise:
        - ✅ Complete Infura Ethereum API support
        - ✅ Patial Websockets API support
        - ✅ Parsing TxPool content into native values
        - ✅ Event loops functionality
        - ✅ Supports Web3View - `WKWebView` with injected "web3" provider
        - ✅ Possibility to add / remove "middleware" that intercepts, modifies and even cancel transaction workflow on stages "before assembly", "after assembly" and "before submission"
        - ✅ Literally following the BIP/EIP standards:
[BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki), [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki), [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki), [EIP-20](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md), [EIP-67](https://github.com/ethereum/EIPs/issues/67), [EIP-155](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-155.md), [EIP-681](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-681.md), [EIP-721](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-721.md), [EIP-165](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-165.md), [EIP-777](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-777.md), [EIP-820](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-820.md), [EIP-888](https://github.com/ethereum/EIPs/issues/888), [EIP-1400](https://github.com/ethereum/EIPs/issues/1411), [EIP-1410](https://github.com/ethereum/EIPs/issues/1410), [EIP-1594](https://github.com/ethereum/EIPs/issues/1594), [EIP-1643](https://github.com/ethereum/EIPs/issues/1643), [EIP-1644](https://github.com/ethereum/EIPs/issues/1644), [EIP-1633](https://github.com/ethereum/EIPs/issues/1634), [EIP-721x](https://github.com/loomnetwork/erc721x), [EIP-1155](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1155.md), [EIP-1376](https://github.com/ethereum/EIPs/issues/1376), [ST-20](https://github.com/PolymathNetwork/polymath-core)

        - ✅ RLP encoding
        - ✅ Batched requests in concurrent mode
        - ✅ Base58 encoding scheme
        - ✅ Formatting to and from Ethereum Units
        - ✅ Comprehensive Unit and Integration Test Coverage

1. [Boilertalk/Web3.swift](https://github.com/Boilertalk/Web3.swift)
   - __Web3 library for Swift. Sign transactions and interact with Smart Contracts in the Ethereum Network.__
   - `pod 'Web3', '~> 0.4.1'`
   - Ethereum Web3 Swift library implementation (the latest commit was on 1 Sep 2018) with the following unrealized features:
    - ✅ realized modularity
    - ❌ no ENS
    - ❌ no TxPool
    - ❌ no EIP681 support
    - ❌ no event loops
    - ❌ less supported ERCs (only ERC-20, ERC-165, ERC-721)

1. [Web3Swift.io (0.0.3)](https://github.com/zeriontech/Web3Swift)
   - __Web3 library for Swift. Construct and sign transactions, interact with smart contracts.__
   - `pod 'Web3Swift.io', '~> 0.0.3'`
   - ❌ no TxPool
   - ❌ no ENS
   - ❌ no EIP681 support
   - ❌ no event loops
   - ❌ less support ERCs (only ERC-20)


1. [web3swift.pod (2.1.10)](https://github.com/bankex/web3swift)
   - __Web3 implementation in pure Swift for iOS, macOS, tvOS, watchOS and Linux
   - 🧊 development is frozen. We continue our work in [this repo](https://github.com/matter-labs/web3swift).
    - ❌ unreliable and too bad EIP681 parsing: [BANKEX](https://github.com/BANKEX/web3swift/blob/master/web3swift/EthURL/EthURL.swift), [MATTER](https://github.com/matterinc/web3swift/blob/develop/web3swift/Utils/Classes/EIP681.swift)
    - ❌ inconvenient, concise way to implement TxPool on promises: [BANKEX](https://github.com/BANKEX/web3swift/commit/621a172960bf1d2bce3be8923223e841bdd53aca), [MATTER](https://github.com/matterinc/web3swift/commit/45a7dabca468887b27789114b554a6671a415a0d)
    - ❌ not support ERCs


3. [MercuryProtocol web3.swift](https://github.com/MercuryProtocol/web3.swift) - just currently unsupported (the latest commit was on 8 Mar 2018) Ethereum Web3 Swift library implementation with the following unrealized features:
    - ❌ no ERCs support
    - ❌ no TxPool
    - ❌ no Smart contracts interaction
    - ❌ no ENS
    - ❌ no EIP-681 support
    - ❌ no event loops


1. [web3.swift (0.3.2)](https://github.com/argentlabs/web3.swift)
   - __Ethereum API for Swift__
   - `pod 'web3.swift', '~> 0.3.2'`


1. [Web3Sw1ft (0.0.1)](https://github.com/BlockStoreApp/Web3Swift)
   - __Web3 library in Swift__
   - `pod 'Web3Sw1ft', '~> 0.0.1'`

---

This is an open wiki page.
Feel free to add/update the state of the libraries. 👍 