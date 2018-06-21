# SyncKit for CoreData

Import the right QSCloudKitSynchronizer category for your data stack and create a synchronizer:

```objc

#import <SyncKit/QSCloudKitSynchronizer+CoreData.h>

...

self.synchronizer = [QSCloudKitSynchronizer cloudKitPrivateSynchronizerWithContainerName:@"your-container-name" managedObjectContext:self.managedObjectContext];

...

//Synchronize
[self.synchronizer synchronizeWithCompletion:^(NSError *error) {
    if (error) {
        //Handle error
    }
}];
```

This creates a `QSCloudKitSynchronizer` object configured with a `QSCoreDataAdapter` for your model. The adapter registers changes in your model objects so they can be uploaded next time you synchronize data, and it applies changes from downloaded records to your model.

By default, the adapter will save your Core Data model during synchronization, but custom logic can be provided by assigning a custom `QSCoreDataAdapterDelegate`.

## Identifying objects

Your CoreData classes should conform to `QSPrimaryKey` and implement its `+ (nonnull NSString *)primaryKey` method to return the name of a stored property that should be used as primary key.
Primary keys should have a unique value for each object of the same class, and this value should not change in the lifetime of the object.

If you were using SyncKit before version 0.3.0 and you would like to adopt primary keys, check the [migration guide](https://github.com/mentrena/SyncKit/wiki/Core-Data-migrations).

## Limitations

CloudKit doesn't support ordered relations or many-to-many relationships, so those won't work.