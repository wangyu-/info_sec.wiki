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

#### dnat.c
##### api_iptc_entry_get(...各种参数):
生成一条SNAT/DNAT规则对应的ipt_entry结构体。流程：1.malloc一个结构体ipt_entry,对应一条iptables规则 2. 把各种参数填到ipt_entry中。分成ipt_entry公共部分，match部分，target部分 3.返回这个填好的ipt_entry结构体

ipt_entry的结构：
```
struct ipt_entry
{
        struct ipt_ip ip;
            /* 所要匹配的报文的IP头信息 */
        unsigned int nfcache;
            /* 位向量，标示本规则关心报文的什么部分，暂未使用 */
        u_int16_t target_offset;
            /* target区的偏移，通常target区位于match区之后，而match区则在ipt_entry的末尾；
            初始化为sizeof(struct ipt_entry)，即假定没有match */
        u_int16_t next_offset;
            /* 下一条规则相对于本规则的偏移，也即本规则所用空间的总和，
            初始化为sizeof(struct ipt_entry)+sizeof(struct ipt_target)，即没有match */
    unsigned int comefrom;
            /* 位向量，标记调用本规则的HOOK号，可用于检查规则的有效性 */
    struct ipt_counters counters;
            /* 记录该规则处理过的报文数和报文总字节数 */
    unsigned char elems[0];
            /*target或者是match的起始位置 */
}
```
更多细节见参考资料。

##### api_iptc_entry_add(const struct ipt_entry *fw, const char * table, const char *chain)
接收一个把一个ipt_entry对应的规则添加到指定的table和chain中。具体过程：

1.调用iptc_init()从内核获得指定table的所有规则，返回的结果在一个xtc_handle结构中。 

2.调用iptc_append_entry()把ipt_entry对应的规则添加到xtc_handle中的指定的chain中。

3.调用iptc_commit，把xtc_handle结构中的规则写回内核。

##### int api_iptc_entry_del(const struct ipt_entry *fw, const char *table, const char *chain)
跟api_iptc_entry_add类似。只是第2步中的由iptc_append_entry()添加换成了由iptc_delete_entry()删除。


### 参考资料

#### netfilter

https://www.ibm.com/developerworks/cn/linux/l-ntflt/index.html
https://www.digitalocean.com/community/tutorials/a-deep-dive-into-iptables-and-netfilter-architecture

#### libiptc
https://www.tldp.org/HOWTO/Querying-libiptc-HOWTO/index.html   (备用链接：ftp://ftp.iitb.ac.in/LDP/en/Querying-libiptc-HOWTO/Querying-libiptc-HOWTO-single.html)

https://bani.com.br/2012/05/programmatically-managing-iptables-rules-in-c-iptc/
http://wiki.tldp.org/iptc%20library%20HOWTO