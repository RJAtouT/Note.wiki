###### 2018-01-13

在运行周师兄给的脚本的时候，对于 chmod +x 和 chmod 777 存在着疑惑。有什么区别，以及有什么用处呢？
***
### _**ls -l**_ 

对当前目录ls -l指令，可以看到很详细的文件或者文件夹属性。例如我的mysql-script几个文件的属性。  
> [yhzhang@n75 mysql-script]$ ls -l  
> total　37440  
> -rw-r--r--　1　yhzhang　student　2777　Jan  1 15:54 example_create.sql  
> -rw-r--r--　1　yhzhang　student　9732　Oct  9 14:45 example_populate.sql  
> -rw-r--r--　1　yhzhang　student　38222195　Jan  1 20:36 spacegroups.sql  
> -rw-r--r--　1　yhzhang　student　49703　Jan  1 19:46 Total.sql  
> -rw-r--r--　1　yhzhang　student　43731　Jan  1 19:26 vasp_potentials.sql  

-rw-r--r--是chmod关注的重点，其实应该如此分段 | - | rw- | r-- | r-- |。

Wikipedia的说明:
> _drwxr--r--_  
> In this example, drafts is a directory (denoted by the file descriptor d), and the characters after this indicate the permissions:  
> rwx: the owner (fred) has the right to read (r), write (w) and execute (x)  
> r--: group members (users part of the editors group) have read-only permissions; write and execute are not permitted, as denoted by the hyphen characters (-)  
> r--: others (users aside from the owner or members of editors) have read-only permissions; write and execute are not permitted  

说简单就是，第一部分指的是文件类型。如果是普通文件就是'-'，如果是文件夹就是'd'(directory)。后面三个部分，分别是拥有者的、同组用户的、其他所有人的r(read)w(write)e(execute)权限。
***
### _**chmod**_   

chmod 修改权限有几种方式有三种，分别是[八进制模式(Octal modes)、符号模式(Symbolic modes)、特殊模式(Special modes)]。  
* 八进制模式(Octal modes)
###### 个人认为称为二进制模式更为合适 =-=

就是对于rwe可以理解为二进制的三位，启动就是1，关闭就是0。例如可以阅读、可以编辑、可以执行就是 rwe -> 111 八进制下就是7。同理我们可以获得各种选择下的八进制数。

| \# | Permission | 权限 | rwx |
|:---:|:---:|:---:|:---:|  
| 7 | read, write and execute | 读、写、执行 | rwx |  
| 6 | read and write | 读、写 | rw- |  
| 5 | read and execute | 读、执行 | r-x |  
| 4 | read only | 读 | r-- |  
| 3 | write and execute | 写、执行 | -wx |  
| 2 | write only | 写 | -w- |  
| 1 | execute only | 执行 | --x |  
| 0 | none | 无权限 | --- |

因此很容易理解，我们常说的 chmod 777 和 chmod 755 分别就是 三种类型用户都获得rwe权限 和 文件所有者获得rwe权限、同组及其他用户可以读取及执行权限，但是不能修改。

* 符号模式(Symbolic modes)

> chmod [references][operator][modes] file ...

其中references指明我们应用的目标用户，如果在缺省的情况下默认为所有用户。


| Reference | Class | Description | 
|:---:|:---:|:---:|   
| u | owner | file's owner | 
|  |  | 文件所有者 |  
| g | group | users who are members of the file's group | 
|  |  | 文件所有者所在组 |
| o | others | users who are neither the file's owner nor members of the file's group |
|  |  | 所有其他用户 |
| a | all | all three of the above, same as ugo |
|  |  | 所有用户, 相当于 ugo。 |

操作(operator)的效果则如下。

| Operator | Description |
|:---:|:---:|
| + | adds the specified modes to the specified classes |
|  | 为指定的用户类型增加权限。 |
| - | removes the specified modes from the specified classes |  
|  | 去除指定用户类型的权限。 |
| = | the modes specified are to be made the exact modes for the specified classes |  
|  | 设置指定用户权限的设置，即将用户类型的所有权限重新设置。 |

模式(Mode)选择，对于rwe有着不同的效果，同时还包含了部分的特殊模式的指令。

| Mode | Name | Description | 
|:---:|:------:|:---:|  
| r | read | read a file or list a directory's contents | 
|  | 读 | 读取一个文件或者显示文件夹内容的权限。 |
| w | write | write to a file or directory | 
|  | 写 | 修改一个文件或者文件夹的权限。 |
| x | execute | execute a file or recurse a directory tree | 
|  | 执行 | 执行一个文件或者递归目录树的权限。 |
| X | special execute | which is not a permission in itself but rather can be used instead of x. It applies execute permissions to directories regardless of their current permissions and applies execute permissions to a file which already has at least one execute permission bit already set (either owner, group or other). It is only really useful when used with '+' and usually in combination with the -R option for giving group or other access to a big directory tree without setting execute permission on normal files (such as text files), which would normally happen if you just used "chmod -R a+rx .", whereas with 'X' you can do "chmod -R a+rX ." instead | 
|  | 特殊执行 | 大写的X的作用是，赋予文件夹执行的权限即访问的权限，但是不赋予普通文件执行的权限，除非本身就具有执行的权限。通常对于较为庞大的文件夹使用，同时通常配合-R使用，使得可以访问文件夹内所有子文件夹的权限，但不修改普通文件的属性。 |
| s | set uid/gid | details in Special modes section | 
|  | 设用户或用户组 |  setuid:设置使文件在执行阶段具有文件所有者的权限；setgid:该权限只对目录有效。目录被设置该位后，任何用户在此目录下创建的文件都具有和该目录所属的组相同的组。(setuid 只对文件有效) (setgid 只对目录有效)  |
| t | sticky | details in Special modes section | 
|  | 粘滞位 | 如果希望用户能够修改文件但同时不能删除文件,则可以对文件使用sticky bit位。(sticky只对文件有效)  |

所以我们常用的 chmod +x 代表赋予所有的用户执行(execute)的权限。

* 特殊模式(Special modes)

| Command | Explanation |
|:---:|:---:|
| chmod a+r file/directory | adds read permission for all classes (i.e. owner, group and others) |
|  | 赋予所有用户读取的权限。 |
| chmod +r file/directory | adds read permission for all classes depending on umask |
|  | 赋予所有用户读取的权限（缺省默认为所有用户）。 |
| chmod a-x file/directory | removes execute permission for all classes |
|  | 移除所有用户执行文件或访问文件夹的权限。 |
| chmod a+rx file/directory | adds read and execute permissions for all classes |
|  | 赋予所有用户读取和执行的权限。 |
| chmod u=rw,g=r,o= file/directory | sets read and write permission for owner, sets read for group, and denies access for others |
|  | 将文件所有者权限设为读写，将同组用户权限设为读取，其他用户不赋予任何权限。 |
| chmod -R u+w,go-w directory | adds write permission to the directory and all its contents (i.e. Recursively) for owner, and removes write permission for group and others |
|  | 对文件夹及其所有内容，赋予文件所有者修改的权限，移除同组及其他用户修改的权限。 |
| chmod ug=rw file/directory | sets read and write permissions for owner and group |
|  | 将文件所有者及同组用户的权限设为读写。 |
| chmod 664 file/directory | sets read and write permissions for owner and group, and provides read to others. |
|  | 将文件所有者及同组用户的权限设为读写，将其他用户的权限设为仅有读取。 |
| chmod 0744 file/directory | sets read, write, and execute permissions for owner, and sets read permission for group and others (the 0 specifies no special modes) |
|  | 将文件所有者的权限设为读写及执行，将同组用户及其他用户的权限设为仅有读取。（开头的0表示没有特殊模式） |
| chmod 1755 file | sets sticky bit, sets read, write, and execute permissions for owner, and sets read and execute permissions for group and others (this suggests that the script be retained in memory) |
|  | 将文件所有者的权限设为读写及执行，将同组用户及其他用户的权限设为读写。（开头的1表示粘滞位模式）将文件设置为粘滞位，即不能删除，常驻于内存中。 |
| chmod 4755 file/directory | sets UID, sets read, write, and execute permissions for owner, and sets read and execute permissions for group and others |
|  | 将文件所有者的权限设为读写及执行，将同组用户及其他用户的权限设为读写。（开头的4表示setuid模式）该特殊模式可以使得所有用户运行具有和文件所有者相同的权限。 |
| chmod 2755 file/directory | sets GID, sets read, write, and execute permissions for owner, and sets read and execute permissions for group and others |
|  | 将文件所有者的权限设为读写及执行，将同组用户及其他用户的权限设为读写。（开头的2表示setgid模式）该特殊模式可以使得所有用户运行具有和同组用户相同的权限。 |
| chmod -R u+rwX,g-rwx,o-rx directory | Recursively (i.e. on all files and directories in personalStuff) adds read, write, and special execution permissions for owner, removes read, write, and execution permissions for group, and removes read and execution permissions for others |
|  | 对文件夹及其所有内容，赋予文件所有者读写执行的权限，移除同组用户读写执行的权限，移除其他用户读取和执行的权限。 |
| chmod -R a-x+X directory | Recursively (i.e. on all files and directories in publicDocs) removes execute permission for all classes and adds special execution permission for all classes |
|  | 对文件夹及其所有内容，移除所有用户执行的权限，但是保留文件夹访问的权限。 |

***
### **总结**

综上， chmod +x 是比较简单的赋予执行权限的方式，但是考虑特殊情况及安全性最好还是不同情况不同赋予权限。我们最好使用 chmod u+x 或者是 chmod 744 。

###### 内容主要参考自Wikipedia，为了防止以后自己忘了。同时在整理的过程中也可以加强记忆，故做如下记录。
