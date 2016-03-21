### Welcome to the csv_tools wiki!
(under contruction)

**Standart delimiter in these tools not comma, but semicolon.**<br>
But you can change it.<br>
I know csv = commna separated values, but reality is diffrent ;-) in my surroundings.<br>
All tools ignore the opportunity to have a newline at column.

<br>
<br>
**csv_columns.pl**

Display column position.<br>
Useful tool for .cvs files, with more then ten columns.
<br>
<br>
<br>
**csv_display.pl**

Why csv_dislay, when exist great tools like cut?
Because delimiter ',' is insidious. :-) and exist situations when cut not eunough.
options of csv_display are answer:

<pre>
    Usage ./csv_display.pl [OPTION]... [filename.csv]
Without last parameter filename script read standard input

        -h      print this help message
        -d      set other then default delimiter ';' for .csv file
        -f      which of the columns will be displayed
                1-3 or 1:3 are same for range of values
                4,2,8 columns for selection
                id,name,age columns for selection by name
        -n      delimiter for output, usefull for conversion format
        -r      name of columns as regexp
        -i      ignore case sensitive, It makes sense only using with the parameter -r

Some examples:

./csv_display.pl -d ',' -f 1-5
./csv_display.pl -f 2,3,5
./csv_display.pl -d '   ' -f 1:3
./csv_display.pl -d '   ' -n ':' -f 1:3
./csv_display.pl -f id,name,age
./csv_display.pl -r name,date,address -i
</pre>

**csv_join**

...reliable substitute join(man 1 join)...

