#Setting up
Include the library.
```
#include <CvJoyInterface>
```

Instantiate the class.
```
vJoyInterface := new CvJoyInterface()
```

Check the interaface to vJoy is open OK (Optional).
```
if (vJoyInterface.vJoyEnabled()){
	...
}
```
You are now ready to rock!

#Settings
###SingleStickMode
By Default, SingleStickMode is On.  
When SingleStickMode is On, the library will automatically Acquire a decvice if you try to issue a `SetBtn` or `SetAxis` command on an un-Acquired stick (Relinquishing any stick it currently has Acquired).  
If you wish to control multiple vjoy sticks at one time, set the *SingleStickMode*  property of the interface object to 0 like so:
```
vJoyInterface.SingleStickMode := 0
```
If you do this, you will have to manually Acquire and Relinquish sticks in accordance with the vJoy spec.

Note that this setting only limits one script from operating one stick at a time.   
Multiple scripts using this library, running all at the same time, with this option on - would each be able to control one stick.

#Commands
Most Commands are identical to the vJoy SDK documentation.

##Additions

####SetAxisByIndex
Set Axis by Index number.  
eg x = 1, y = 2, z = 3, rx = 4.  
*Automatically acquires the device if not acquired.*
```
SetAxisByIndex(value, index)
value (float):  New value for axis (0...32768)
index (int):    Number of Axis to set.
```

####SetAxisByName
Sets the Axis by Name   
eg "x", "y", "z", "rx"   
```
SetAxisByName(value, name)
value (float):  New value for axis (0...32768)
name (string):  Name of Axis to set.
```

####GetStatusName
Converts Status to human readable form
```
GetStatusName()
Returns: "OWN", "FREE", "BUSY", "MISS" or "????"
```

####IsAvailable
Is this device available to be Acquired?
```
IsAvailable()
Returns 1 or 0
```

