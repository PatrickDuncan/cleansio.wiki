# What this does
Cleans up temporary files - both slice files and the main temporary file - upon program exit. 

# Where it is
The `cleanup()` function in cleansio/cleansio.py.

# How it works
The `cleanup()` function itself just tries to delete files. What I added was a loop in `main()` which adds the cleanup function as a handler for a variety of signals (such as Ctrl+C), and for program exit.