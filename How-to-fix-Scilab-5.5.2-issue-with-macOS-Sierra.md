There is a problem in running the Scilab 5.5.2 using the macOS Sierra. Please try this trick meanwhile Scilab is trying to fix the problem:

1. open terminal (cmd+space keys and search for terminal, open terminal [it´s a program])

2. insert the following command:

cp /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBLAS.dylib /Applications/scilab-5.5.2.app/Contents/MacOS/lib/thirdparty/

3. execute the command

At least for me it worked just fine.

-JV
