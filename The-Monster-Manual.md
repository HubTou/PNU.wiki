# [The Monster Manual](https://en.wikipedia.org/wiki/Monster_Manual)
This page lists the commands available in POSIX or modern FreeBSD, along with the short description provided by the [whatis](https://www.freebsd.org/cgi/man.cgi?query=whatis)(1) command, links to manual pages in POSIX and FreeBSD, [FreeBSD source code](https://github.com/freebsd/freebsd-src), number of Single Lines of Code (without comments), Languages identified, and eventual [Jargon file](http://www.catb.org/jargon/html/index.html) entry..

## POSIX commands

### POSIX commands selected for reimplementation
Command|Whatis|POSIX|man|src|SLOC|Languages|Jargon|Comments
---|---|---|---|---|---|---|---|---
admin||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/admin.html)|||||[jargon](http://www.catb.org/jargon/html/A/admin.html)||
alias||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/alias.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/alias)|1|Bash|||
ar|create, modify, and extract from archives|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ar.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ar)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/ar)|1082|C|||
asa|interpret carriage-control characters|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/asa.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=asa)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/asa)|77|C|||
at|queue, examine or delete jobs for later execution|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/at.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=at)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/at)|1065|C|||
awk|pattern-directed scanning and processing language|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/awk.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=awk)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/awk)|0||[jargon](http://www.catb.org/jargon/html/A/awk.html)||
basename||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/basename.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/basename)|83|C|||
batch||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/batch.html)|||||[jargon](http://www.catb.org/jargon/html/B/batch.html)||
bc|arbitrary-precision decimal arithmetic language and calculator|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/bc.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=bc)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/bc)|57|C|||
bg|shell builtin|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/bg.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=bg)||||||
c99|standard C language compiler|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/c99.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=c99)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/c99)|66|C|||
cal|displays a calendar and the date of Easter|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cal.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=cal)||||||
cat|concatenate and print files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cat.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=cat)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/cat)|350|C|[jargon](http://www.catb.org/jargon/html/C/cat.html)||
cd||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cd.html)|||||||
cflow||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cflow.html)|||||||
chgrp|change group|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/chgrp.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=chgrp)||||||
chmod|change file modes|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/chmod.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=chmod)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/chmod)|261|C, Bash|||
chown|change file owner and group|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/chown.html)|[man(8)](https://www.freebsd.org/cgi/man.cgi?query=chown)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.sbin/chown)|353|C, Bash|||
cksum|display file checksums and block counts|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cksum.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=cksum)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/cksum)|356|C|||
cmp|compare two files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cmp.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=cmp)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/cmp)|447|C, Bash|||
comm|select or reject lines common to two files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/comm.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=comm)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/comm)|168|C, Bash|||
command||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/command.html)|||||||
compress|compress and expand data|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/compress.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=compress)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/compress)|854|C, Bash, Objective-C|[jargon](http://www.catb.org/jargon/html/C/compress.html)||
cp|copy files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cp.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=cp)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/cp)|710|C, Bash|||
crontab|maintain crontab files for individual users (V3)|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/crontab.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=crontab)||||||
csplit|split files based on context|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/csplit.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=csplit)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/csplit)|302|C, Bash|||
ctags|create a tags file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ctags.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ctags)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/ctags)|952|C|||
cut|cut out selected portions of each line of a file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cut.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=cut)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/cut)|346|C, Bash|||
cxref||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cxref.html)|||||||
date|display or set date and time|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/date.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=date)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/date)|731|C, Bash|||
dd|convert and copy a file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/dd.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=dd)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/dd)|1419|C, Bash|[jargon](http://www.catb.org/jargon/html/D/dd.html)||
delta||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/delta.html)|||||[jargon](http://www.catb.org/jargon/html/D/delta.html)||
df|display free disk space|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/df.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=df)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/df)|425|C|||
diff|differential file and directory comparator|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/diff.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=diff)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/diff)|2090|C, Bash|[jargon](http://www.catb.org/jargon/html/D/diff.html)||
dirname||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/dirname.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/dirname)|40|C|||
du|display disk usage statistics|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/du.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=du)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/du)|478|C, Bash|||
echo|write arguments to the standard output|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/echo.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=echo)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/echo)|88|C, Bash|||
ed|text editor|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ed.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ed)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/ed)|2216|C, Bash, D, REBOL|[jargon](http://www.catb.org/jargon/html/E/ed.html)||
env|set environment and execute command, or print environment|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/env.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=env)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/env)|401|C|||
ex|text editors|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ex.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ex)||||||
expand|expand tabs to spaces, and vice versa|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/expand.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=expand)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/expand)|126|C|||
expr|evaluate expression|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/expr.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=expr)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/expr)|0||||
false|return false value|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/false.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=false)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/false)|11|C|||
fc|shell builtin|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/fc.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=fc)||||||
fg|shell builtin|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/fg.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=fg)||||||
file||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/file.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/file)|0||||
find|walk a file hierarchy|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/find.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=find)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/find)|1839|C, Bash|||
fold|fold long lines for finite width output device|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/fold.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=fold)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/fold)|164|C, Bash|||
fort77||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/fort77.html)|||||||
fuser|list IDs of all processes that have one or more files open|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/fuser.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=fuser)||||||
gencat|NLS catalog compiler|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/gencat.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=gencat)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/gencat)|431|C|||
get||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/get.html)|||||||
getconf|retrieve standard configuration variables|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/getconf.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=getconf)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/getconf)|344|C, Bash, Awk|||
getopts|shell builtin|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/getopts.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=getopts)||||||
grep|file pattern searcher|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/grep.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=grep)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/grep)|1464|C, Bash|[jargon](http://www.catb.org/jargon/html/G/grep.html)||
hash||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/hash.html)|||||||
head|display first lines of a file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/head.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=head)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/head)|208|C, Bash|||
iconv||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/iconv.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/iconv)|149|C|||
id|return user identity|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/id.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=id)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/id)|343|C|||
ipcrm|remove the specified message queues, semaphore sets, and shared segments|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ipcrm.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ipcrm)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/ipcrm)|199|C|||
ipcs|report System V interprocess communication facilities status|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ipcs.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ipcs)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/ipcs)|565|C|||
jobs|shell builtin|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/jobs.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=jobs)||||||
join|relational database operator|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/join.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=join)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/join)|461|C, Bash|||
kill|terminate or signal a process|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/kill.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=kill)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/kill)|130|C|||
lex|fast lexical analyzer generator|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/lex.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=lex)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/lex)|5122|C, Awk|||
link||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/link.html)|||||||
ln|link files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ln.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ln)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/ln)|353|C, Bash|||
locale|get locale-specific information|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/locale.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=locale)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/locale)|776|C, Bash|||
localedef|define locale environment|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/localedef.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=localedef)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/localedef)|2936|C|||
logger|make entries in the system log|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/logger.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=logger)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/logger)|315|C|||
logname|display user's login name|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/logname.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=logname)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/logname)|29|C|||
lp||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/lp.html)|||||||
ls|list directory contents|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ls.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ls)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/ls)|2232|C, Bash|||
m4|macro language processor|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/m4.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=m4)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/m4)|2433|C, Bash|||
mailx|send and receive mail|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/mailx.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=mailx)||||||
make|maintain program dependencies|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/make.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=make)||||||
man|display online manual documentation pages|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/man.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=man)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/man)|691|Bash|||
mesg|display (do not display) messages from other users|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/mesg.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=mesg)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/mesg)|56|C|||
mkdir|make directories|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/mkdir.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=mkdir)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/mkdir)|147|C, Bash|||
mkfifo|make fifos|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/mkfifo.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=mkfifo)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/mkfifo)|59|C|||
more|opposite of more|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/more.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=more)||||||
mv|move files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/mv.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=mv)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/mv)|543|C, Bash|||
newgrp|change to a new group|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/newgrp.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=newgrp)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/newgrp)|200|C|||
nice|execute a utility at an altered scheduling priority|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/nice.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=nice)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/nice)|58|C|||
nl|line numbering filter|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/nl.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=nl)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/nl)|267|C|||
nm||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/nm.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/nm)|0||||
nohup|invoke a utility immune to hangups|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/nohup.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=nohup)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/nohup)|66|C|||
od|octal, decimal, hex, ASCII dump|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/od.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=od)||||||
paste|merge corresponding or subsequent lines of files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/paste.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=paste)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/paste)|187|C|||
patch|apply a diff file to an original|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/patch.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=patch)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/patch)|2886|C, Bash|[jargon](http://www.catb.org/jargon/html/P/patch.html)||
pathchk|check pathnames|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/pathchk.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=pathchk)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/pathchk)|114|C|||
pax|read and write file archives and copy directory hierarchies|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/pax.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=pax)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/pax)|6802|C, Perl|||
pr|print files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/pr.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=pr)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/pr)|1223|C, Bash|||
printf|formatted output|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/printf.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=printf)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/printf)|509|C, Bash|||
prs||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/prs.html)|||||||
ps|process status|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ps.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=ps)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/ps)|2028|C|||
pwd|return working directory name|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/pwd.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=pwd)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/pwd)|60|C|||
qalter||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qalter.html)|||||||
qdel||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qdel.html)|||||||
qhold||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qhold.html)|||||||
qmove||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qmove.html)|||||||
qmsg||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qmsg.html)|||||||
qrerun||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qrerun.html)|||||||
qrls||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qrls.html)|||||||
qselect||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qselect.html)|||||||
qsig||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qsig.html)|||||||
qstat||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qstat.html)|||||||
qsub||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/qsub.html)|||||||
read||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/read.html)|||||||
renice|alter priority of running processes|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/renice.html)|[man(8)](https://www.freebsd.org/cgi/man.cgi?query=renice)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/renice)|109|C|||
rm|remove directory entries|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/rm.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=rm)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/rm)|383|C, Bash|||
rmdel||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/rmdel.html)|||||||
rmdir|remove directories|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/rmdir.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=rmdir)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/rmdir)|81|C, Bash|||
sact||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sact.html)|||||||
sccs||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sccs.html)|||||||
sed|stream editor|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sed.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=sed)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/sed)|2261|C, Bash|||
sh|command interpreter (shell)|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=sh)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/sh)|10842|C, Bash|||
sleep|suspend execution for an interval of time|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sleep.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=sleep)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/sleep)|52|C|[jargon](http://www.catb.org/jargon/html/S/sleep.html)||
sort|sort or merge records (lines) of text and binary files|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sort.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=sort)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/sort)|4148|C|||
split|split a file into pieces|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/split.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=split)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/split)|261|C|||
strings||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/strings.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/strings)|0||||
strip||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/strip.html)|||||||
stty|set the options for a terminal device interface|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/stty.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=stty)|[src](https://github.com/freebsd/freebsd-src/tree/main/bin/stty)|875|C|||
tabs|set terminal tabs|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tabs.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tabs)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tabs)|147|C|||
tail|display the last part of a file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tail.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tail)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tail)|1021|C, Bash|||
talk|talk to another user|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/talk.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=talk)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/talk)|835|C|||
tee|duplicate standard input|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tee.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tee)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tee)|99|C|[jargon](http://www.catb.org/jargon/html/T/tee.html)||
test||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/test.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/bin/test)|599|C, Bash|[jargon](http://www.catb.org/jargon/html/T/test.html)||
time|time command execution|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/time.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=time)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/time)|213|C|||
touch|change file access and modification times|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/touch.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=touch)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/touch)|267|C|||
tput|terminal capability interface|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tput.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tput)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tput)|137|C, Bash|||
tr|translate characters|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tr.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tr)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tr)|889|C, Bash|||
true|return true value|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/true.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=true)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/true)|9|C|||
tsort|topological sort of a directed graph|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tsort.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tsort)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tsort)|253|C|||
tty|return user's terminal name|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/tty.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=tty)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/tty)|34|C|[jargon](http://www.catb.org/jargon/html/T/tty.html)||
type||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/type.html)|||||||
ulimit||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ulimit.html)|||||||
umask||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/umask.html)|||||||
unalias|shell builtin|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/unalias.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=unalias)||||||
uname|display information about the system|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uname.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=uname)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/uname)|207|C|||
uncompress|compress and expand data|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uncompress.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=uncompress)||||||
unexpand|expand tabs to spaces, and vice versa|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/unexpand.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=unexpand)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/unexpand)|140|C|||
unget||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/unget.html)|||||||
uniq|report or filter out repeated lines in a file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uniq.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=uniq)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/uniq)|256|C|||
unlink||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/unlink.html)|||||||
uucp||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uucp.html)|||||||
uudecode|encode/decode a binary file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uudecode.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=uudecode)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/uudecode)|325|C, Bash|||
uuencode||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uuencode.html)||[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/uuencode)|151|C, Bash|||
uustat||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uustat.html)|||||||
uux||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/uux.html)|||||||
val||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/val.html)|||||||
vi|text editors|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/vi.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=vi)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/vi)|21|C|[jargon](http://www.catb.org/jargon/html/V/vi.html)||
wait||[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/wait.html)|||||||
wc|word, line, character, and byte count|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/wc.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=wc)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/wc)|262|C|||
what|show what versions of object modules were used to construct a file|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/what.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=what)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/what)|80|C|||
who|display who is on the system|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/who.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=who)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/who)|217|C|||
write|send a message to another user|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/write.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=write)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/write)|218|C|||
xargs|construct argument list(s) and execute utility|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/xargs.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=xargs)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/xargs)|570|C, Bash|||
yacc|an LALR(1) parser generator|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/yacc.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=yacc)|[src](https://github.com/freebsd/freebsd-src/tree/main/usr.bin/yacc)|6|Bash|||
zcat|compression/decompression tool using Lempel-Ziv coding (LZ77)|[posix](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/zcat.html)|[man(1)](https://www.freebsd.org/cgi/man.cgi?query=zcat)||||||


### Discarded POSIX commands

## FreeBSD /bin commands

## FreeBSD /usr/bin commands