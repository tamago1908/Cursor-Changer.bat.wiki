## How long batch?
Currently, this batch (Cursor Changer) is built with a large amount of code that has been combined into a single batch. The number of lines of code continues to grow with each update, and currently stands at over 5,000 lines of code.  
Even the creator can no longer keep track of how it all works.

At least, to summarize the process briefly,
Startup > detection of the presence of a configuration file and a first-time startup determination > loading of configuration > initialization of variables, etc. > startup screen > menu, and so on. I've kept it very simple, though.

## What are you using Code language?
And the language used mainly within the batch process includes batch, of course, but not only that. powershell and vbs are also included. Currently, vbs code is on the decline and is being replaced entirely by powershell. (The reason is that vbs code has to generate a file to run, which conflicts with my goal of doing something sophisticated with only one batch process and without generating any dynamic files.)

The powershell code is inevitably slower to execute, but that can't be helped.