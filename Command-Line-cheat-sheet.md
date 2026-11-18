# Unix Cheat Sheet
### Here is a command line cheat sheet that I have started while working through pop gen projects
### Another great resource is [here](https://bioinformaticsworkbook.org/Appendix/Unix/UnixCheatSheet.html#gsc.tab=0)

* Cat vs Echo
Cat opens a file and prints whats inside
Echo prints what you tell it to print

for example: 
<html>
<body>
<!--StartFragment-->
I want to... | Use
-- | --
Check the value stored in $BASEDIR | echo "$BASEDIR"
Check the value stored in $FASTQC | echo "$FASTQC"
Print a message inside a loop | echo "$SAMPLE"
Read the contents of fastq_list.txt | cat "$SAMPLELIST"
Read the contents of fastq_table.tsv | cat "$SAMPLETABLE"
See the first 10 lines of a file | head "$SAMPLETABLE"
See the files inside a directory | ls "$BASEDIR"

<!--EndFragment-->
</body>
</html>


