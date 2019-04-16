### 代码结构
所有代码在iptc_test文件夹下：
```
[wangyu@localhost iptc_test]$ ls
clear.sh  CMakeLists.txt  dep.txt  drop.c  include  libiptc  Makefile  nat.c
```
`nat.c`:实现端口转发的源码。

`clear.sh`:一个清空所有iptables规则的脚本，以免本机有其他iptables干扰了端口转发，导致演示失败。

`drop.c`：跟端口转发没关系，演示如何添加一条drop规则的源码。（drop规则添加起来更简单，先看drop.c再看nat.c比较容易理解）（只实现了添加，没有删除功能）

`include`:一些头文件，来自iptables-1.4.14源码包。

`libiptc`:一个iptables依赖的底层库，来自iptables-1.4.14源码包。

`Makefile`:一般使用这个makefile即可。

`CMakeLists.txt `：用这个cmake的makefile可以把代码导入clion，阅读起来比较方便。

`dep.txt`:一个简单的文档，俩面有一些内核模块的依赖关系。

### 运行环境

ubuntu18(4.15.0内核)和rhel7(3.10.0内核)下测试通过。不需任何外部编译依赖。

### 编译运行

##### 修改地址端口(可选)
```
char my_ip[]="192.168.22.153";  //监听在哪个地址，写成0.0.0.0可表示监听在所有  
int my_port=8080;  //监听在哪个端口

char dst_ip[]="45.66.77.88";   //目标地址
int dst_port=80;   //目标端口，也就是表示把前面监听的端口转发到目标地址的哪个端口。
```
##### 编译
运行make。
##### 运行
```
./dnat add #添加nat规则
./dnat del #删除nat规则
```
##### 验证
用`iptables-save`看规则是否添加成功。
从第三台机器访问192.168.22.153:80，测试端口转发是否成功。（在本机上测试不行）

### 关键代码
```

```

### 参考资料

#### netfilter

https://www.ibm.com/developerworks/cn/linux/l-ntflt/index.html
https://www.digitalocean.com/community/tutorials/a-deep-dive-into-iptables-and-netfilter-architecture

#### libiptc
https://www.tldp.org/HOWTO/Querying-libiptc-HOWTO/index.html   (备用链接：ftp://ftp.iitb.ac.in/LDP/en/Querying-libiptc-HOWTO/Querying-libiptc-HOWTO-single.html)

https://bani.com.br/2012/05/programmatically-managing-iptables-rules-in-c-iptc/
http://wiki.tldp.org/iptc%20library%20HOWTO