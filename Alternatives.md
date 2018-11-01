### Here is a list of alternatives (but none satisfied our requirements) with quick review of pros and cons of them.

1. [BANKEX Foundation web3swift](https://github.com/BANKEX/web3swift) - the project we did for the Bankex Foundation that we stopped supporting
    - unreliable and too bad EIP681 parsing: [BANKEX web3swift EIP681](https://github.com/BANKEX/web3swift/blob/master/web3swift/EthURL/EthURL.swift), [MATTER web3swift EIP681](https://github.com/matterinc/web3swift/blob/develop/web3swift/Utils/Classes/EIP681.swift)
    - we've got much more convenient, concise way to implement txPool on promises: [BANKEX web3swift txPool PR](https://github.com/BANKEX/web3swift/commit/621a172960bf1d2bce3be8923223e841bdd53aca), [MATTER web3swift txPool PR](https://github.com/matterinc/web3swift/commit/45a7dabca468887b27789114b554a6671a415a0d)

2. [Zerion Web3Swift](https://github.com/zeriontech/Web3Swift) - just Ethereum Web3 library implementation for Swift
    - no ERC721 support
    - no txPool
    - no ENS
    - no EIP681 support