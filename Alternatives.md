### Here is a list of alternatives (but none satisfied our requirements) with quick review of pros and cons of them.

1. [BANKEX Foundation web3swift](https://github.com/BANKEX/web3swift) - the project we did for the Bankex Foundation that we stopped supporting. Just a small part of what makes our repo different from their.
    - unreliable and too bad EIP681 parsing: [BANKEX](https://github.com/BANKEX/web3swift/blob/master/web3swift/EthURL/EthURL.swift), [MATTER](https://github.com/matterinc/web3swift/blob/develop/web3swift/Utils/Classes/EIP681.swift)
    - we've got much more convenient, concise way to implement TxPool on promises: [BANKEX](https://github.com/BANKEX/web3swift/commit/621a172960bf1d2bce3be8923223e841bdd53aca), [MATTER](https://github.com/matterinc/web3swift/commit/45a7dabca468887b27789114b554a6671a415a0d)
    - we've also implemented event loops functionality
    - much less supported ERCs

2. [Zerion Web3Swift](https://github.com/zeriontech/Web3Swift) - just Ethereum Web3 Swift library implementation with the following unrealized features:
    - no TxPool
    - no ENS
    - no EIP681 support
    - no event loops
    - much less supported ERCs (only ERC-20)

3. [MercuryProtocol web3.swift](https://github.com/MercuryProtocol/web3.swift) - just currently unsupported (the latest commit was on 8 Mar 2018) Ethereum Web3 Swift library implementation with the following unrealized features:
    - no ERCs support
    - no TxPool
    - no Smart contracts interaction
    - no ENS
    - no EIP-681 support
    - no event loops

4. [Boilertalk Web3.swift](https://github.com/Boilertalk/Web3.swift) - Ethereum Web3 Swift library implementation (the latest commit was on 1 Sep 2018) with the following unrealized features:
    - no ENS
    - no TxPool
    - no EIP681 support
    - no event loops
    - much less supported ERCs (only ERC-20, ERC-165, ERC-721)

But they've realized (and we've got it in nearest future realizes): modularity