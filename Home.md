Welcome to the osproject wiki!

# CLI arguments:

## short commands:
<B>-o NAMEFILE</B> -> define the desired output file<BR>
<B>-e NAMEFILE</B> -> define the desired error file<BR>
<B>-t NAMEFILE</B> -> define the desired template file<BR>
<B>-m MAXLEN</B> -> define the desired MAXLEN<BR>
<B>-c CODE</B> -> define the desired CODE (true or false)<BR>

## extended commands:
<B>--outfile=NAMEFILE</B> -> define the output file<BR>
<B>--errfile=NAMEFILE</B> -> define the error file<BR>
<B>--tmpfile=NAMEFILE</B> -> define the template file<BR>
<B>--maxlen=MAXLEN</B> -> define the desired MAXLEN<BR>
<B>--code=CODE</B> -> define the desired CODE (true or false)<BR>

MAXLEN is set by default
CODE is set true by default
output, error and template file if not specified by the user, are set by default respectively to "outputfile.txt", "errorfile.txt" and "templatefile.txt"

user can only choose each single file at most once, but is not required to define all the desired files
i.e: the user may choose a different output file, but leave the default template file, also the user can use those command in the order he desires.


## Example of execution:
./shell --maxlen=100 -o "output.txt" --errfile="pippo.txt" -t "newtemp.txt"