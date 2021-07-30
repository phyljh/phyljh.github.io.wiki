# Shell script study
------------------------------------------------------------------------------------

## *1. Shell Something Out*
```
`$printf "%-5s %-10s %-4.2f\n" 1 Sarath 80.3456`    ( - left alignment)

`$echo -n " without new line"`

 

`$echo -e "\e[1;31m This is red text \e[0m"`

reset = 0, black = 30, red = 31,
green = 32, yellow = 33, blue = 34, magenta = 35, cyan = 36, and white = 37

 

`$echo -e "\e[1;42m Green Background \e[0m"`

reset = 0, black = 40, red = 41, green = 42, yellow = 43, blue = 44,
magenta = 45, cyan = 46, and white=47
```
------------------------------------------------------------------------
```
`$ pgrep gedit`

`$ cat /proc/XXXX/environ | tr '\0' '\n'`
```
---------------------------------------------------------------------------------------------
```
`export PATH="$PATH:/home/user/bin"`
```
------------------------------------------------------------------------------------------

```bash
$ var=12345678901234567890
$ echo ${#var}
```
20

------------------------------------------------------------------------------------------
```
`prepend() { [ -d "$2" ] && eval $1=\"$2':'\$$1\" && export $1; }`

`prepend() { [ -d "$2" ] && eval $1=\"$2\$\{$1:+':'\$$1\}\" && export $1 ; }`
```

---------------------------------------------------------------------------------------------

```bash
$ let no+=6

$ result=$[ $no1 + 5 ]

$ result=$(( no1 + 50 ))

$ result=`expr 3 + 4`

$ result=$(expr $no1 + 5)

$ echo "4 * 0.56" | bc

$ echo "scale=2;3/8" | bc

$ echo "obase=10;ibase=2;$no" | bc

$ echo "sqrt(100)" | bc #Square root
$ echo "10^10" | bc #Square
```

---------------------------------------------------------------------------------------------

```bash
$ cmd 2>stderr.txt 1>stdout.txt

$ cmd 2>&1 output.txt 

$ cmd &> output.txt

$ cmd 2>/dev/null

$ cat a* | tee -a out.txt | cat -n

$ echo who is this | tee -
```

/dev/stdin

/dev/stdout

/dev/null


 

```bash
$ cat<<EOF>log.txt

LOG FILE HEADER
This is a test log file
Function: System statistics
EOF
```

 

```bash
$ exec 3<input.txt

$ cat <& 3

$ exec 5>>input.txt

$ echo appended line >&5
```

---------------------------------------------------------------------------------------------------

```bash
$ array_var=(1 2 3 4 5 6)

$ array_var[1]="test2"

$ index=5
$ echo ${array_var[$index]}

$ echo ${array_var[*]}

$ echo ${array_var[@]}

$ echo ${!array_var[@]}

$ echo ${#array_var[*]}

 

$ declare -A fruits_value

$ fruits_value=([apple]='100dollars' [orange]='150 dollars')

$ $ echo "Apple costs ${fruits_value[apple]}"

$ echo ${!fruits_value[*]}

 

$ echo 'alias cmd="command seq"' >> ~/.bashrc

$ \command
```

----------------------------------------------------------------------------------------------------
P30

$ tput cols

$ tput lines

$ tput longname

$ tput cup 10 10

$ tput smul

$ tmput rmul

----------------------------------------------------------------------------------------------------
P31


#!/bin/sh

echo -e "Enter password: "
stty -echo
read password
stty echo
echo
echo Password read

------------------------------------------------------------------------------------------------
P32

$ date
Thu May 20 23:09:04 IST 2010

$ date +%s
1290047248

$ date --date "Thu Nov 18 08:07:21 IST 2010" +%s
1290047841

$ date --date "Jan 20 2001" +%A
Saturday

$ date "+%d %B %Y"
20 May 2010

 

 

#!/bin/bash
#Filename: time_take.sh

start=$(date +%s)
commands;
statements;
end=$(date +%s)
difference=$(( end - start))
echo Time taken to execute commands is $difference seconds

....

 

----------------------------------------------------
33P


#!/bin/bash

#Filename: sleep.sh

echo -n Count:
tput sc
count=0;
while true;
do
if [ $count -lt 40 ];
then
let count++;
sleep 1;
tput rc
tput ed
echo -n $count;
else exit 0;
fi
done

-----------------------------------------------------
P35


bash -x script.sh

set -x

echo kkk

set +x

 

#!/bin/bash
function DEBUG()
{
[ "$_DEBUG" == "on" ] && $@ || :
}

for i in {1..10}
do
DEBUG echo $i
done

$ _DEBUG=on ./script.sh

---------------------------------------------------------------------
P37


function fname() 
{ 
statements; 
} 
Or alternately, 
fname() 
{ 
    echo $1, $2; #Accessing arg1 and arg2 
    echo "$@"; # Printing all arguments as list at once 
    echo "$*"; # Similar to $@, but arguments taken as single entity 
    return 0; # Return value 
}

$ export -f fname

$ fname ; # executes function

$ fname arg1 arg2 ; # passing args

$ echo $?;

--------------------------------------------------P39

$ ls | cat -n > out.txt

$ cmd_output=$(ls | cat -n)

$ cmd_output=`ls | cat -n`

$ echo $cmd_output

------------------------------------------------P41

pwd;
(cd /bin; ls);
pwd;

-------------------------------------------------------P42

$ out="$(cat text.txt)

$ echo$out
1
2
3

-------------------------------------------------------------------P42

$ read -n 2 var
$ echo $var

 

$ read -st 2 -d":" var

----------------------------------------------------------------------

repeat()
{
while true
do
$@ && return
done
}

repeat wget -c http://www.example.com/software-0.1.tar.gz

--------------------------------------------------------------------------------P44
```bash
#!/bin/bash

#Desc: Illustration of IFS

line="root:x:0:0:root:/root:/bin/bash"

oldIFS=$IFS;

IFS=":"

count=0

for item in $line;

do

[ $count -eq 0 ] && user=$item;

[ $count -eq 6 ] && shell=$item;

let count++

done;

IFS=$oldIFS

echo $user\'s shell is $shell;
```


-----------------------------------------------------------------------P46

for var in list;
do
commands; # use $var
done

 

for i in {a..z}; do actions; done;

 

for((i=0;i<10;i++))
{
    commands; # Use $i
}

 

while condition
do
    commands;
done

 

function fname()
{
statements;
}
Or alternately,
fname()
{
statements;
}
x=0;
until [ $x -eq 9 ]; # [ $x -eq 9 ] is the condition
do
    let x++;

    echo $x;
done

 

--------------------------------------------------------------------P47

if condition;
then
   commands;
fi

 

if condition;
then
   commands;
else if condition; then
   commands;
else
   commands;
fi

 

[ $var1 -ne 0 -a $var2 -gt 2 ] # using and -a
[ $var1 -ne 0 -o var2 -gt 2 ] # OR -o

 

[ -f $file_var ]: This returns true if the given variable holds a regular
file path or filename
[ -x $var ]: This returns true if the given variable holds a file path or
filename that is executable
[ -d $var ]: This returns true if the given variable holds a directory path
or directory name
[ -e $var ]: This returns true if the given variable holds an existing file
[ -c $var ]: This returns true if the given variable holds the path of a
character device file
[ -b $var ]: This returns true if the given variable holds the path of a
block device file
[ -w $var ]: This returns true if the given variable holds the path of a file
that is writable
[ -r $var ]: This returns true if the given variable holds the path of a file
that is readable
[ -L $var ]: This returns true if the given variable holds the path of a symlink

 

fpath="/etc/passwd"
if [ -e $fpath ]; then
   echo File exists;
else
   echo Does not exist;
fi

------------------------------------------------P50

 

[[ $str1 = $str2 ]]

[[ $str1 == $str2 ]]

[[ $str1 != $str2 ]]

[[ $str1 > $str2 ]]

[[ -z $str1 ]]

[[ -n $str1 ]]:

 

str1="Not empty "
str2=""
if [[ -n $str1 ]] && [[ -z $str2 ]];
then
echo str1 is nonempty and str2 is empty string.
fi

------------------------------------------------------------------P51

 

 

 

## *2 Have a Good Command*

$ echo 'Text through stdin' | cat - file.txt

 

$ cat -s multi_blank.txt # Squeeze adjacent blank lines

 

$ cat -T file.py

 

$ cat -n lines.txt

 

$ script -t 2> timing.log -a output.session

type commands;

exit

$ scriptreplay timing.log output.session

--------------------------------------------------------------------------P58

$ find /home/users -path "*/slynux/*" -print

$ find . -regex ".*\(\.py\|\.sh\)$"

$ find . -iregex ".*\(\.py\|\.sh\)$"

$ find . -mindepth 2 -name "f*" -print

$ find . -type d -print

$ find . -type f -print

$ find . -type l -print

File type Type argument
Regular file f
Symbolic link l
Directory d
Character special device c
Block device b
Socket s
FIFO p

 

 

$ find . -type f -atime -7 -print

$ find . -type f -atime 7 -print

$ find . -type f -atime +7 -print

 

 -amin (access time)
 -mmin (modification time)
 -cmin (change time)

 

$ find . -type f -amin +7 -print

$ find . -type f -newer file.txt -print

 

$ find . -type f -size +2k

$ find . -type f -size -2G

 

$ find . -type f -name "*.swp" -delete

 

$ find . -type f -perm 644 -print

 

$ find . -type f -user slynux -print

 

$ find . -type f -user root -exec chown slynux {} \;

 

$ find . -type f -mtime +10 -name "*.txt" -exec cp {} OLD \;

 

$ find devel/source_path \( -name ".git" -prune \) -o \( -type f -print \)

 

$find . -type f -name "*.txt" -print0 | xargs -0 rm -f

 

$ cat args.txt | xargs -I {} ./cecho.sh -p {} -l

 

$cat files.txt | ( while read arg; do cat $arg; done )

------------------------------------------------------------------------------P73

 
```bash
$ echo 12345 | tr '0-9' '9876543210'

 

$ echo "tr came, tr saw, tr conquered." | tr 'a-zA-Z' 'n-za-mN-ZA-M'

 

$ tr '\t' ' ' < file.txt

 

$ echo "Hello 123 world 456" | tr -d '0-9'
Hello world

 

$ echo hello 1 char 2 next 4 | tr -d -c '0-9 \n'

 

$ echo "GNU is     not     UNIX. Recursive      right ?" | tr -s ' '
GNU is not UNIX. Recursive right ?

 

 

$cat sum.txt | echo $[ $(tr '\n' '+' ) 0 ]
```
 
```
 alnum: Alphanumeric characters
 alpha: Alphabetic characters
 cntrl: Control (nonprinting) characters
 digit: Numeric characters
 graph: Graphic characters
 lower: Lowercase alphabetic characters
 print: Printable characters
 punct: Punctuation characters
 space: Whitespace characters
 upper: Uppercase characters
 xdigit: Hexadecimal characters
```

 

$ tr '[:lower:]' '[:upper:]'

 

--------------------------------------------------------------------------------------P77

$ md5sum filename > file_sum.md5

 

$ md5sum -c file_sum.md5

 

-----------------------------------------------------------------------------------P79

 
```bash
$ sort file1.txt file2.txt > sorted.txt

$ sort file1.txt file2.txt -o sorted.txt

 

$ sort -C file

$ sort -n file.txt

$ sort -r file.txt

$ sort -M file.txt (by months)

 

$ sort -m sorted1.txt sorted2.txt

 

# Sort reverse by column1
$ sort -nrk 1 data.txt

4 linux 1000
3 bsd 1000
2 winxp 4000
1 mac 2000
# -nr means numeric and reverse

 

$ sort -z data.txt | xargs -0

 

$ uniq -z file.txt | xargs -0 rm
```


 

 

----------------------------------------------------------------------------P88
```
$ filename=`mktemp`

 

$ dirname=`mktemp -d`

 

$ mktemp text.XX

test.2tc
```
 

---------------------------------------------------------------------------P89

 

$ split -b 10k data.file -d -a 4 split_file

 

$ split -l 10 data.file

 

$ csplit server.log /SERVER/ -n  2 -s {*} -f server -b "%02d.log"

--------------------------------------------------------------------------------------------------

Pattern Matching

${variable#pattern} 

${variable##pattern}

${variable%pattern}

${variable%%pattern}

${variable/pattern/string}

${variable//pattern/string}

Expression Result

path  /home/cam/book/long.file.name
${path##/*/}                                       long.file.name

${path#/*/}                            cam/book/long.file.name

$path                    /home/cam/book/long.file.name

${path%.*}          /home/cam/book/long.file

${path%%.*}          /home/cam/book/long

-------------------------------------------------------------------------------------------------------------

#!/bin/bash
#Filename: interactive.sh

read -p "Enter number:" no ;
read -p "Enter name:" name
echo You have entered $no, $name;

 

$ echo -e "1\nhello\n" | ./interactive.sh

 

 

#!/bin/bash

#Filename: checkword.sh

word=$1
grep "^$1$" /usr/share/dict/british-english -q
if [ $? -eq 0 ]; then
   echo $word is a dictionary word;
else
   echo $word is not a dictionary word;
fi

$ ./checkword.sh ful

-----------------------------------------------------------------------P98

#/bin/bash
#filename: generate_checksums.sh

PIDARRAY=()

for file in File1.iso File2.iso File3.iso

do

   md5sum $file &

   PIDARRAY+=("$!")

done

wait ${PIDARRAY[@]}

------------------------------------------------------------------------P102

 

 

## *3 File in, File out*

 

$ dd if=/dev/zero of=junk.data bs=1M count=1

 

 

$ sort A.txt -o A.txt ; sort B.txt -o B.txt

$ comm A.txt B.txt -3 | sed 's/^t//'

---
P110

$ file -b filename

 
```bash
# chattr +i file
# chattr -i file
```

---
P119

 
```bash
$ seq 11 | head -n -5

$ tail -n +(M+1)

 

$ PID=$(pidof gedit)

$ tail -f file.txt --pid $PID

 

 

 

$ file -b filename
```
ASCII text

 

 

----
P122
```bash
while read line;
do something
done < filename
```
 
<(find $path -type f -print)

 

 
```bash
#!/bin/bash

if [ $# -ne 1 ];
then
echo "Usage is $0 basepath";
exit
fi
path=$1
declare -A statarray;
while read line;
do
ftype=`file -b "$line" | cut -d, -f1`
let statarray["$ftype"]++;
done < <(find $path -type f -print)
echo ============ File types and counts =============
for ftype in "${!statarray[@]}";
do
echo $ftype : ${statarray["$ftype"]}
done
```
 

 

$ seq 11 | head -n -5
1

2

3

4

5

6

 

 

 

$ dmesg | tail -f

 

$ PID=$(pidof Foo)
$ tail -f file --pid $PID

---
## *4 Texting and Driving*
---
P144
```
To match an IP address, we can write the regex as follows:
[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}
Or:
[[:digit:]]{1,3}\.[[:digit:]]{1,3}\.[[:digit:]]{1,3}\.[[:digit:]]
{1,3}
```
---
P152
```bash
$ grep "test" file* -lZ | xargs -0 rm
```
---
P156
```
$ cat delimited_data.txt
No;Name;Mark;Percent
1;Sarath;45;90
2;Alex;49;98
3;Anu;45;90
$ cut -f2 -d";" delimited_data.txt
Name
Sarath
Alex
Anu


$ cat range_fields.txt
abcdefghijklmnopqrstuvwxyz
abcdefghijklmnopqrstuvwxyz
abcdefghijklmnopqrstuvwxyz
abcdefghijklmnopqrstuvwxy

$ cut range_fields.txt -c1-3,6-9 --output-delimiter ","
abc,fghi
abc,fghi
abc,fghi
abc,fghi

```

---
P158
```
$ sed 's/pattern/replace_string/' file
$ cat file | sed 's/pattern/replace_string/'
```
```
$ sed 's/text/replace/' file >newfile
$ mv newfile file

$ sed -i 's/text/replace/' file
```
`$ sed 's/pattern/replace_string/g' file`

```
$ echo thisthisthisthis | sed 's/this/THIS/3g'
thisthisTHISTHIS
```
`$ sed '/^$/d' file`

```bash
$ cat sed_data.txt
11 abc 111 this 9 file contains 111 11 88 numbers 0000
$ sed -i 's/\b[0-9]\{3\}\b/NUMBER/g' sed_data.txt
$ cat sed_data.txt
11 abc NUMBER this 9 file contains NUMBER 11 88 numbers 0000
```
```bash
$ echo this is an example | sed 's/\w\+/[&]/g'
[this] [is] [an] [example]
```

```bash
$ echo this is digit 7 in a number | sed 's/digit \([0-9]\)/\1/'
this is 7 in a number
```

```bash
$ echo seven EIGHT | sed 's/\([a-z]\+\) \([A-Z]\+\)/\2 \1/'
EIGHT seven
```
---
P162

awk 'BEGIN{ print "start" } pattern { commands } END{ print "end" }' file
```bash
$ awk 'BEGIN { i=0 } { i++ } END{ print i}' filename
```
---
P163
```bash
$ echo -e "line1\nline2" | awk 'BEGIN{ print "Start" } { print } END{
print "End" } '
Start
line1
line2
End
```


---
P167
```bash
$ echo | awk '{ "grep root /etc/passwd" | getline cmdout ; print cmdout }'
```
```bash
echo | awk '{ for(i=0;i<10;i++) { print i; }}'
```

---
P246
```
# ifconfig eth0 hw ether 00:1c:bf:87:25:d5
```

```
# route add default gw 192.168.0.1 wlan0
```

---
P259
```
$ ssh mec@192.168.0.1 "echo user: $(whoami);echo OS: $(uname)"
```
```
ssh -X jaehyunlee@10.177.196.68 "code"

```
```
$ scp -r /home/slynux user@remotehost:/home/backups
```

```
$ ssh-keygen -t rsa
```

```
$ ssh USER@REMOTE_HOST "cat >> ~/.ssh/authorized_keys" < ~/.ssh/id_rsa.pub
```

```
# sshfs -o allow_other user@remotehost:/home/path /mnt/mountpoint
# umount /mnt/mountpoint
```

---
P280
```
$ du -a DIRECTORY
$ du file1 file2
$ du -h
$ du -c DIRECTORY
$ du --max-depth 2 DIRECTORY
$ du -ak /home/slynux | sort -nrk 1 | head -n 4
$ find . -type f -exec du -k {} \; | sort -nrk 1 | head
```
---
P285
```
$ time COMMAND
$ /usr/bin/time -a -o output.txt COMMAND
$ /usr/bin/time -f "Time: %e %U %S" -o lll.txt
$ /usr/bin/time -f "Time: %U" uname> command_output.txt 2>time.log
```
```
$ kill -l
$ kill PID
$ kill -s SIGNAL PID
 SIGHUP 1: Hangup detection on death of the controlling process or terminal
 SIGINT 2: Signal which is emitted when Ctrl + C is pressed
 SIGKILL 9: Signal used to force kill the process
 SIGTERM 15: Signal used to terminate a process by default
 SIGTSTP 20: Signal emitted when Ctrl + Z is pressed
$ kill -s SIGKILL PROCESS_ID
$ kill -9 PROCESS_ID

$ killall process_name
$ killall -9 gedit


```

```
$ who
$ w
$ users
$ uptime
```
```
$ hostname
$ uname -n
$ uname -a
$ uname -r
$ uname -m

$ uname -m
$ cat /proc/cpuinfo
$ cat /proc/meminfo | head -1
$ cat /proc/partitions
```

```
$ crontab -e
$ crontab<<EOF
02 * * * * /home/slynux/script.sh
EOF
- Minute (0 - 59)
- Hour (0 - 23)
- Day (1 - 31)
- Month (1 - 12)
- Weekday (0 - 6)
- COMMAND (the script or command to be executed at the specified time)
@reboot command

$ crontab -l

```
```
$ import -window root screenshot.png
$ import -window window_id screenshot.png
```


