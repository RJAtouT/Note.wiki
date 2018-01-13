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

就是对于rwe可以理解为二进制的三位，启动就是1，关闭就是0.例如可以阅读、可以编辑、可以执行就是 rwe -> 111 八进制下就是7。同理我们可以获得各种选择下的八进制数。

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

因此很容易理解，我们常说的 chmod 777 和 chmod 755 分别就是 三种类型用户都获得rwe权限 和 拥有者获得rwe及其他类型用户可以读及执行，但是不能修改。

* 符号模式(Symbolic modes)

> chmod [references][operator][modes] file ...

其中references指明我们应用的目标用户，如果在缺省的情况下默认为所有用户。


| Reference | Class | Description | 
|:---:|:---:|:---:|  
| u | owner | file's owner | 
| g | group | users who are members of the file's group | 
| o | others | users who are neither the file's owner nor members of the file's group | 
| a | all | all three of the above, same as ugo | 

操作(operator)的效果则如下。

|Operator | Description|
|:---:|:---:|
| + | adds the specified modes to the specified classes |
| - | removes the specified modes from the specified classes |  
| = | the modes specified are to be made the exact modes for the specified classes |  

模式(Mode)选择，对于rwe有着不同的效果，同时还包含了部分的特殊模式的指令。

 | Mode | Name | Description | 
|:---:|:---:|:---:|  
 | r | read | read a file or list a directory's contents | 
 | w | write | write to a file or directory | 
 | x | execute | execute a file or recurse a directory tree | 
 | X | special execute | which is not a permission in itself but rather can be used instead of x. It applies execute permissions to directories regardless of their current permissions and applies execute permissions to a file which already has at least one execute permission bit already set (either owner, group or other). It is only really useful when used with '+' and usually in combination with the -R option for giving group or other access to a big directory tree without setting execute permission on normal files (such as text files), which would normally happen if you just used "chmod -R a+rx .", whereas with 'X' you can do "chmod -R a+rX ." instead | 
 | s | setuid/gid | details in Special modes section | 
 | t | sticky | details in Special modes section | 

所以我们常用的 chmod +x 代表赋予所有的用户执行(execute)的权限。

* 特殊模式(Special modes)

略

***
### **总结**

综上， chmod +x 是比较简单的赋予执行权限的方式，但是考虑特殊情况及安全性最好还是不同情况不同赋予权限。我们最好使用 chmod u+x 或者是 chmod 744 。

###### 内容主要参考自Wikipedia，为了防止以后自己忘了。同时在整理的过程中也可以加强记忆，故做如下记录。
