# SyncKit for Realm

## Requirements

Your model classes must have a primary key.

## How to use

Objective-C:
```objc

#import <SyncKit/QSCloudKitSynchronizer+Realm.h>

...

self.synchronizer = [QSCloudKitSynchronizer cloudKitSynchronizerWithContainerName:@"your-container-name" realmConfiguration:self.realm.configuration];

...

//Synchronize
[self.synchronizer synchronizeWithCompletion:^(NSError *error) {
    if (error) {
        //Handle error
    }
}];
```

Swift:
```swift
@import SyncKit

...

synchronizer = QSCloudKitSynchronizer.cloudKitSynchronizer(containerName: "your-container-name", configuration: realm.configuration)

...

// Synchronise
synchronizer.synchronize { [weak self] (error) in
            ...
}
```

## Limitations

CloudKit doesn't support ordered relations or many-to-many relationships, so SyncKit will ignore your RLMArray/Array properties. It is recommended to model your many-to-one relationships using RLMLinkingObjects/LinkingObjects and Object properties:

```objc
@interface QSCompany : RLMObject

@property (readonly) RLMLinkingObjects *employees;

@end

...

@interface QSEmployee : RLMObject

@property (nonatomic, strong) QSCompany *company;

@end

```