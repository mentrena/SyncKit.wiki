# SyncKit for CoreData

Import SyncKit and create a synchronizer:

```swift

import SyncKit

...

synchronizer = CloudKitSynchronizer.privateSynchronizer(containerName: "your-iCloud-container-name",
                                                                     managedObjectContext: self.coreDataStack.managedObjectContext)

...

// Synchronize
synchronizer.synchronize { error in
	...
}
```

This creates a `CloudKitSynchronizer` object configured with a `CoreDataAdapter` for your model. The adapter registers changes in your model objects so they can be uploaded next time you synchronize data, and it applies changes from downloaded records to your model.

By default, the adapter will save changes to your Core Data model for you during synchronization, but custom logic can be provided by assigning a custom `CoreDataAdapterDelegate`.

## Identifying objects

Your CoreData classes should conform to `PrimaryKey` and implement its `static func primaryKey() -> String` method to return the name of a stored property that should be used as primary key.
Primary keys should have a unique value for each object of the same class, and this value should not change in the lifetime of the object.

If you were using SyncKit before version 0.3.0 and you would like to adopt primary keys, check the [migration guide](https://github.com/mentrena/SyncKit/wiki/Core-Data-migrations).

## Limitations

CloudKit doesn't support ordered relations or many-to-many relationships, so those won't work.