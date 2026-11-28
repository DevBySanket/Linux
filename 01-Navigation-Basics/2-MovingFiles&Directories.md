<b>mv</b></br>
You can move a file to a new location using the mv command.

<b>mv filename pathwhereuwanttomv</b>

<b>mv folder/filename .</b>  
You can move that file back to your home directory by using the special dot reference to refer to the current directory.

<b>mv oldname newname</b>  
The mv command is also used to rename files and directories.


<b>***Note : If you are renaming a file and choose a name that already exists, the previous file will be overwritten by the file you are moving.***</b>  



<b>cp</b>  
The cp command can make a new copy of an existing item.

<b>cp file3 file4</b>


<b>***Note: if file4 already existed in the above example, its content would be completely replaced by the content of file3***</b>



<b>-r</b>  
In order to copy entire directories, you must include the -r option to the command. This stands for “recursive”, as it copies the directory, plus all of the directory’s contents.

<b>cp -r some again</b>  
For instance, to copy the some directory structure to a new structure called again

<b>cp file1 again</b>  
This will create a new copy of file1 and place it inside of the again directory.
