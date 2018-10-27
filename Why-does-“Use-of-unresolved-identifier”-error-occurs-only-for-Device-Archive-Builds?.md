I've been working with CocoaPods using several dependencies, and I have tested my project and it works perfectly using the simulator, but I'm unable to build my project for a real device with the error: "Use of unresolved identifier". The Pod that's causing the problem is web3swift and there are a number of Classes that the compiler can't find when I try to build for a device, ie.

```swift
let contract = web3.contract(contractABI, at EthereumAdress(Rinkeby.address))  
```
**Error: Use of unresolved identifier " EthereumAdress"**

I have no idea why this problem occurs exclusively when I try to build/archive for a real device.

I'm hopeless about this issue as it goes beyond my knowledge, I'd really appreciate your help (the solutions from StackOverflow that I've tried did not work for me)

### ANSWER:
This issue has been resolved for the latest versions of web3_swift, since this issue is quite old now


[TODO - Answer @ José Estrella Campaña]

source:https://stackoverflow.com/questions/48939394/why-does-use-of-unresolved-identifier-error-occurs-only-for-device-archive-bui