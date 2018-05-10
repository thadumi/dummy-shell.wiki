Welcome to the osproject wiki!

# CLI arguments:

## short commands:
<B>-o NAMEFILE</B> -> path to output file<BR>
<B>-e NAMEFILE</B> -> path to error file<BR>
<B>-t NAMEFILE</B> -> path to template file<BR>
<B>-m MAXLEN</B> -> maximum limit of characters that the log file can contain<BR>
<B>-c CODE</B> -> define the desired CODE (true or false)<BR>
<B>-v </B> -> use for verbose mode<BR>

## extended commands:
<B>--outfile=NAMEFILE</B> -> define the output file<BR>
<B>--errfile=NAMEFILE</B> -> define the error file<BR>
<B>--tmpfile=NAMEFILE</B> -> define the template file<BR>
<B>--maxlen=MAXLEN</B> -> define the desired MAXLEN<BR>
<B>--code=CODE</B> -> (true or false) to insert into the file the return cod of the commands executed<BR>
<B>--verbose -> se on the verbose mode, the shell will tell you it's doing
MAXLEN is setted  by default to 1000
CODE is setted to true by default
output, error and template file if not specified by the user, are set by default respectively to "outputfile.txt", "errorfile.txt" and "templatefile.txt", under $HOME/.shell-log/log

The user can only choose every single file at most once but is not required to define all the desired files
i.e: the user may choose a different output file, but leave the default template file, also the user can use those command in the order he desires.


## Example of execution:
./shell --maxlen=1000 -o "/home/user/log/output.txt" --errfile="/home/user/log/pippo.txt" -t "/home/user/template/new-log-template.txt"