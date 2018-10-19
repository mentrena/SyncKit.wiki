# SyncKit

SyncKit is a library for iOS and OS X that automates the process of synchronizing Core Data or Realm models using CloudKit.

SyncKit uses introspection to work with any model. It sits next to your Core Data or Realm stack, making it easy to opt in or out of synchronization without imposing any requirements on your model.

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
pod 'SyncKit/CoreData', '~> 0.6.7'
end

target 'RealmTargetName' do
pod 'SyncKit/Realm', '~> 0.6.7'
end

target 'RealmSwiftTargetName' do
pod 'SyncKit/RealmSwift', '~> 0.6.7'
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
github "mentrena/SyncKit" ~> 0.6.7
```

Run `carthage update` to create the framework, then import it into your project.


## Requirements

Your application must have the right entitlements to use iCloud and CloudKit, and it must link against the CloudKit framework.
Your app is also responsible for handling the cases where a user has not signed into an iCloud account or the current iCloud account changes.
SyncKit 0.6.0 requires iOS 10+ or MacOS 10.12+.
Previous versions support iOS 8.0+ and MacOS 10.10+.

## Example

There are example projects for Core Data, Realm and RealmSwift.

To run the example project, clone the repo, and run `pod install` from the Example directory first.
Because the sample project uses CloudKit you will need to use your Apple Developer account to create an app identifier and iCloud container. Then enable CloudKit for the app by going to your target Capabilities page and make sure the right container is accessible by the app.
In QSAppDelegate replace the sample container name with yours:

```objc

- (QSCloudKitSynchronizer *)synchronizer
{
    if (!_synchronizer) {
        _synchronizer = [QSCloudKitSynchronizer cloudKitSynchronizerWithContainerName:@"your-container-identifier" managedObjectContext:self.managedObjectContext changeManagerDelegate:self];
    }
    return _synchronizer;
}

```

You should then be able to run the sample app. 

## Other resources

Here's a [Swift version](https://github.com/lejeko/synckit) of the Core Data example project, courtesy of LeJeko.

There is also a [video tutorial](https://www.youtube.com/watch?v=rmpDCqZRjI0) courtesy of [http://www.spotlessicode.com](http://www.spotlessicode.com).

## Author

Manuel Entrena, manuel@mentrena.com

## License

SyncKit is available under the MIT license. See the LICENSE file for more info.
