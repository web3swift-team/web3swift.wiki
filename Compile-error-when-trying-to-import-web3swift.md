I am trying to import web3swift into one of my Swift files, but get the compiler 
!Error - No such module 'web3swift'".

The import statements look like this:
```swift
import Geth
import web3swift
```
In my pod file, I have:
```swift
pod 'web3swift', :git => 'https://github.com/MercuryProtocol/web3.swift.git', :branch => 'master'
I have also tried the following fix which hasn't worked:
```
Go to ```swift Build Settings```
Search ```swift Framework Search Paths (case sensitive)```
Double click on ```swift <Multiple values>```
Click the ```swift +
```swift Add $(SRCROOT)``` and set it to recursive

###Answer:

According to your question - probably you are using another repo. Please, kindly check actual version 0.7.0

Installation
web3swift is available through CocoaPods. To install it, simply add the following line to your Podfile:
```swift
pod 'web3swift', git: 'https://github.com/matterinc/web3swift'
```
Run ```swift pod install``` from the command line

It should work fine after that. If you still have problems, feel free to [open issue](https://github.com/matterinc/web3swift/issues) 


[TODO - Answer @skywinder]

source: https://stackoverflow.com/questions/49859007/compile-error-when-trying-to-import-web3swift/50613486#50613486