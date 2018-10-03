# Installation

## Adding SyncKit to your project using Cocoapods

[CocoaPods](http://cocoapods.org) is a dependency manager for Swift and Objective-C Cocoa projects. Install Cocoapods if you don't have it already:

```bash
$ gem install cocoapods
```

And add SyncKit to your `Podfile`. Use the corresponding subspec based on what technology you use for you model:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '10.0'

use_frameworks!

target 'CoreDataTargetName' do
pod 'SyncKit/CoreData', '~> 0.6.4'
end

target 'RealmTargetName' do
pod 'SyncKit/Realm', '~> 0.6.4'
end

target 'RealmSwiftTargetName' do
pod 'SyncKit/RealmSwift', '~> 0.6.4'
end
```

Then install using:

```bash
$ pod install
```

## Adding SyncKit to your project using Carthage

[Carthage](https://github.com/Carthage/Carthage) is a decentralized dependency manager that builds your dependencies and provides you with binary frameworks. Install Carthage if you don't have it already:

```bash
$ brew install carthage
```

Add SyncKit to your `Cartfile`:

```
github "mentrena/SyncKit" ~> 0.6.4
```

Run `carthage update` to create the framework, then import it into your project.
