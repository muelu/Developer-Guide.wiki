In general all classic debugging strategies remain valid to debug MueLu but some specific flags, functions and debugger instructions can help speed up the process!

# Debugging in serial
Run GDB with input arguments:  
```gdb --args ./MueLu_UnitTests.exe --test-name=MakeTentative```

## Break points
If you need to break somewhere try:  
```(gdb) b myFile.cpp:lineWhereToStop```  
sometime this might not work due to dynamic libraries that are not loaded, so you can try putting a first break point in main.cpp and then adding more specific break points from there. You can also make a specific break points conditional on an expression with the following syntax:  
```cond breakpoint# conditional-expression```  
If you are using multiple breakpoints in the same run you can purposely set a variable to skip later conditional break points based on early program behavior, this can be done like this for a string called ```a```:  
```call a.assign("ok");```

To catch exceptions use:  
```(gdb) catch throw```

# Debugging in parallel