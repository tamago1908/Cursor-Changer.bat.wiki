## How long batch?
Currently, this batch (Cursor Changer) runs on a large amount of batch code and powershell code. The number of lines of code keeps going up with each update.  
Right now, it's over 6,000 lines.  
Most of them are from OOBE and old GUI code, but it's still pretty long.  
Cursor Changer is also pretty big, about 300KB at this moments.  
That's pretty unusual for a standalone batch, since Cursor Changer doesn't generate a separate batch files.

## What are you using Code language?
Cursor Changer basically uses Batch and Powershell, no .exe files, vbs, etc.  
Powershell is used for some operations that are difficult to do with Batch files alone (replacing certain parts of txt files, displaying msgboxes, updates, error handlers, etc).  
In fact, these operations can be done without Powershell by preparing a separate batch file, but this is contrary to the goal of Cursor Changer, which is to run by itself and not generate any temporary files.  
Also, Cursor Changer is not using vbs at all, as it requires the creation of a temporary file to run.  
I heard somewhere that vbs is being phased out in recent versions of Windows, and since most of what vbs can do can be done in Powershell, there is little advantage to using vbs.  

The powershell code is inevitably slower to execute, but that can't be helped.