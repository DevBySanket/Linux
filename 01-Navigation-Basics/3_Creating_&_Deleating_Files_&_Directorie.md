<b>mkdir</b><br>The mkdir command allows you to create empty directories.

<b>mkdir directoriename</b>

<b>mkdir directoriename/example</b><br>You can make a directory within the  directory called example by typing

<b>mkdir -p some/other/directories</b><br>The command will make the some directory first, then it will create the other directory inside of that. Finally it will create the directories directory within those two directories.



<b>touch</b><br>This will create an empty file using the name and location specified.

<b>touch file1</b>

<b>touch /home/folder/file2 /home/folder/file3</b><br>You can also create multiple files at the same time. You can use absolute paths as well.



<b>echo</b><br>To create a file with specific content,

<b>echo "Hello, World!" > hello.txt</b>



<b>cat</b><br>To display the content of a single file in the terminal

<b>cat file_name</b>

<b>cat /path/to/filename</b><br>You can also read a file using its complete path instead of just the filename.

<b>cat file_name1 file_name2</b><br>The cat command can display the content of more than one file together. The output of the first file appears first, followed by the second file.

<b>cat > file_name</b> <br>The cat command can be used to create a new file or overwrite an existing file with new content using output redirection (>):

<b>cat file1 file2 > new_file</b><br>The `cat` command can combine the content of one or more files and redirect it into another file using >.



<b>rm</b><br>To delete a file, you can use the rm command.

<b>rm filename</b>

<b>rmdir</b><br>To remove empty directories, you can use the rmdir command.

<b>rmdir dir/diruwan2rm</b>

<b>rm -r</b><br>To remove the directory and everything within it,

<b>rm -r directoryname</b>