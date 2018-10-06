The method `Datacontroller.Rebuild()` will replace the data in your database file with the values from memory, this could be used for periodically saving a non-persistant database to hard drive.

The method `Datacontroller.Drop(true)` will destroy all values in your database file and all entries in memory, completely erasing every record