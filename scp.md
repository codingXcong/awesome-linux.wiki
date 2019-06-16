scp是`secure copy`的缩写，意为安全的拷贝，常用于不同服务器之间文件的拷贝。
### 基本语法
```
scp    -r          $pdir/$fname              $user@$host:$pdir/$fname
命令   递归       要拷贝的文件路径/名称         目的用户@主机:目的路径/名称
```
### 案例
1. 在hadoop01上，将hadoop01中/opt/module目录下的软件拷贝到hadoop02上。
```
[hadoop@hadoop01 /]$ scp -r /opt/module  root@hadoop02:/opt/module
```
2. 在hadoop03上，将hadoop01服务器上的/opt/module目录下的软件拷贝到hadoop03上。
```
[hadoop@hadoop03 opt]$sudo scp -r hadoop@hadoop01:/opt/module /opt/module
```
3. 在hadoop03上操作将hadoop01中/opt/module目录下的软件拷贝到hadoop04上。
```
[hadoop@hadoop03 opt]$ scp -r hadoop@hadoop101:/opt/module root@hadoop04:/opt/module
```
注意：拷贝过来的/opt/module目录，别忘了在hadoop02、hadoop03、hadoop04上修改所有文件的，所有者和所有者组。
