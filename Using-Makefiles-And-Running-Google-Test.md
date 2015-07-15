You may have noticed that some of the tasks for SIP-2015 utilize simple makefiles and Google Test files.
In the case that there is a makefile in one of the folders, it is very simple to attempt to compile your progress.

If there is a makefile named `makefile`, simply run the command `make` in the directory and it will attempt to compile your code.

If there is a makefile with another name, then run the command `make -f file_name`, replacing file_name with the name of the other makefile. Many of the tasks have a makefile named make_tests to compile the Google Test file. In order to compile this, use `make -f make_tests`. 

There are some cases where a Google Test file will be present but there will be no makefile. This is likely because the task is meant to be completed after the lessons on testing and makefiles, and thus the learner is expected to be able to make their own makefile. The command you should use to compile Google Test files with your work is:

`g++ -Wall -std=c++11 <your files here> -lgtest -pthread -o <output file name>`

You should replace the \<your files here\> with the names of the files your wish to compile and \<output file name\> with whatever you want the compiled result to be called. For example, the following command would compile the functions task with its test file, sending the compiled results to a file named "functions_test":

`g++ -Wall -std=c++11 functions_test.cpp functions.cpp -lgtest -pthread -o functions_test`