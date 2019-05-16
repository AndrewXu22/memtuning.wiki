 ## <span style="color:red">nvprof</span>:

see original script: 
`nvprof --metrics flop_count_sp_fma,flop_count_dp_fma,inst_compute_ld_st,inst_executed,inst_fp_32,inst_fp_64,inst_integer,dram_read_transactions,dram_write_transactions --log-file output.log ./spmv`


The nvprof profiling tool enables you to collect and view profiling data from the command-line.

Note: Use `--export-profile` to specify an export file.

Change the scope of subsequent `--events, --metrics, --query-events and --query-metrics` options:

Multiple metric names separated by comma can be specified. Which device(s) are profiled is controlled by the `--devices` option. Otherwise metrics will be collected on all devices. For a list of available metrics, use `--query-metrics`. Use `--metrics all` to profile all metrics available for each device. Use `--devices` and `--kernels` to select a specific kernel invocation. Note: `--metrics all` does not include some metrics which are needed for Visual Profiler's source level analysis. For that, use `--analysis-metrics`.

### **Sort**: 

The “sort” command on Solaris has a “-k” switch for sorting by a particular field. For example, “sort -k 2” will sort by the second field on each line of input. Parts of fields can be further specified with “-k n.m“, says the man page.

For example, “sort -k 2.3” should sort by the second field, starting with the third character in that field.

### Pipe | :

`command1 | command2`

The output of command1 as the input of command 2.

## [awk](https://likegeeks.com/awk-command/):

AWK is a programming language that is designed for processing text-based data, either in files or data streams, or using shell pipes.

define an awk script, use braces surrounded by single quotation marks: `'{print "Hello World"}'`

**-F fs** :   To specify a file separator.

**-f file** :    To specify a file that contains awk script.

*  **$0** for the whole line.
*  **$1** for the first field.
*  **$2** for the second field.
*  **$n** for the nth field.
*  **RS** Specifies the record separator.
*  **FS** Specifies the field separator.
*  **OFS** Specifies the Output separator.
*  **ORS** Specifies the Output separator.
*  **ARGC** Retrieves the number of passed parameters.
*  **ARGV**  Retrieves the command line parameters.
*  **ENVIRON**  Array of the shell environment variables and corresponding values.
*  **FILENAME** The file name that is processed by awk.
*  **NF**  Fields count of the line being processed.
*  **NR**  Retrieves total count of processed records.
*  **FNR**  The record which is processed.
*  **IGNORECASE**  To ignore the character case.

**Print a Text File**:  `awk '{ print }' /etc/passwd`

**Print Specific Field**:

Use : as the input field separator and print first field only i.e. usernames (will print the the first field. all other fields are ignored). Sometimes the separator in some files is not space nor tab but something else. You can specify it using –F option:

`awk -F':' '{ print  }' /etc/passwd`

## awk and gsub:

gsub is the the following built-in String functions of awk.

`gsub(find-regex, replace, string)`

gsub stands for global substitution. It replaces every occurrence of **find-regex** with **replace**. The third parameter is optional. If it is omitted, then $0 is used.

## egrep:

egrep command searches for a text pattern, using extended regular expressions to perform the match. Running egrep is equivalent to running grep with the -E option.

`egrep [options] PATTERN [FILE...]`

**-v, --invert-match**:  It prints the lines that does not match with the pattern.

Example: count the number of lines in lots_o_bits which either start with 1 or end with 01

`egrep -c '^1|01$' lots_o_bits`

## eval:

eval - construct command by concatenating arguments

## wc

'wc' prints one line of counts for each file, and if the file was given as an argument, it prints the file name following the counts. 