The method `Datacontroller.Insert("Key", "value")` will insert the keyvalue pair to your database and if persistence is enabled it will write this change to the file

The method `Datacontroller.Delete("Key")` will delete the keyvalue pair to your database and if persistence is enabled it will write this change to the file

The method `Datacontroller.Lookup("Key")` will return a string with the keyvalue pair in your database

The method `Datacontroller.ValueCheck("Key", "value")` will return true the keyvalue pair matches one in your database

The method `Datacontroller.ContainsKey("Key")` will return true if the key matches a keyvalue pair in your database (does not check value match)