# 通过系统调用添加iptables规则并实现端口转发

## 代码结构
所有代码在iptc_test文件夹下：
```
[wangyu@localhost iptc_test]$ ls
clear.sh  CMakeLists.txt  dep.txt  drop.c  include  libiptc  Makefile  nat.c
```
`nat.c`:实现端口转发的源码。

`clear.sh`:一个清空所有iptables规则的脚本，以免本机有其他iptables干扰了端口转发，导致演示失败。

`drop.c`：跟端口转发没关系，演示如何添加一条drop规则的源码。（drop规则添加起来更简单，先看drop.c再看nat.c比较容易理解）（只实现了添加，没有删除功能）

`libiptc`:一个iptables依赖的底层库，来自iptables-1.4.14源码包。

`include`:一些头文件，来自iptables-1.4.14源码包。(里面也包含了libiptc的头文件)

`Makefile`:一般使用这个makefile即可。

`CMakeLists.txt `：用这个cmake的makefile可以把代码导入clion，阅读起来比较方便。

`dep.txt`:一个简陋的文档，里面有一些内核模块的依赖关系信息。

## 运行环境

ubuntu18(4.15.0内核)和rhel7(3.10.0内核)下测试通过。不需任何外部编译依赖。

## 编译运行

### 修改地址端口
```
char my_ip[]="192.168.22.153";  //本机上的地址，表示监听在哪个地址
int my_port=8080;  //监听在哪个端口

char dst_ip[]="45.66.77.88";   //目标地址
int dst_port=80;   //目标端口，也就是表示把前面监听的端口转发到目标地址的哪个端口。
```
### 编译
运行make。
### 运行
```
./dnat add #添加nat规则
./dnat del #删除nat规则
```
注意：用root运行或加sudo
### 验证
用`iptables-save`看规则是否添加成功。
从第三台机器访问192.168.22.153:80，测试端口转发是否成功。（在本机上测试不行）

## 关键代码

### dnat.c
#### api_iptc_entry_get(...各种参数):
生成一条SNAT/DNAT规则对应的ipt_entry结构体。流程：

1.malloc一个结构体ipt_entry,对应一条iptables规则 

2.把各种参数填到ipt_entry中。要填3个部分：ipt_entry顶层部分，match部分，target部分

2.1 ipt_entry顶层部分：填入SNAT/DNAT规则中的src ip/dst ip。对应规则中的"-d 45.66.77.88/32"部分。

2.2 match的部分：协议类型设置为IPPROTO_TCP， src port/dst port填到 match部分。 对应规则中"-p tcp -m tcp --dport xxx"这部分。

2.3 target的部分：把字符串"SNAT"/"DNAT"填入target->u.user.name。再把一个SNAT/DNAT专用的结构体nf_nat_multi_range填入target->data中，nf_nat_multi_range中保存的是 "--to-destination 45.66.77.88:80"/"--to-source 192.168.22.153"这样的target参数。

3.返回这个填好的ipt_entry结构体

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

#### api_iptc_entry_add(const struct ipt_entry *fw, const char * table, const char *chain)
把一个ipt_entry对应的规则添加到指定的table和chain中。具体过程：

1.调用iptc_init()从内核获得指定table的所有规则，返回的结果在一个xtc_handle结构中。 

2.调用iptc_append_entry()把ipt_entry对应的规则添加到xtc_handle中的指定的chain中。

3.调用iptc_commit()，把xtc_handle结构中的规则写回内核。

#### int api_iptc_entry_del(const struct ipt_entry *fw, const char *table, const char *chain)
跟api_iptc_entry_add类似。只是第2步中的由iptc_append_entry()添加换成了由iptc_delete_entry()删除。

### libiptc/libip4tc.c源码分析
注意libip4tc.c中include了libiptc.c, 编译时候链接的是libip4tc.c,但是实际代码大多都在libiptc.c中。
另外代码里大量用到了宏，严重影响可读性。下面会用`TC_INIT/ipct_init`这种形式表示函数、结构体等的名字，大写的是宏，小写的是实际的名字。

#### TC_INIT/ipct_init(const char *tablename)函数
从内核获得指定table的所有规则，返回的结果在一个xtc_handle结构中，主要流程如下：

1. socket(TC_AF, SOCK_RAW, IPPROTO_RAW); //创建一个raw socket，注意TC_AF是libiptc定义的一个宏，实际就是AF_INET

2. 准备好一个STRUCT_GETINFO/ipt_getinfo结构体info,把info.name设成table的名字， 通过getsockopt(sockfd, TC_IPPROTO, SO_GET_INFO, &info, &s)来获得指定的table的所有规则的总大小info.size，和规则数量info.num_entries。

3. 用alloc_handle(const char *tablename, unsigned int size, unsigned int num_rules)函数分配一个xtc_handle结构体h。
xtc_handle结构如下：
```
struct xtc_handle {
	int sockfd;
	int changed;			 /* Have changes been made? */

	struct list_head chains;

	struct chain_head *chain_iterator_cur;
	struct rule_head *rule_iterator_cur;

	unsigned int num_chains;         /* number of user defined chains */

	struct chain_head **chain_index;   /* array for fast chain list access*/
	unsigned int        chain_index_sz;/* size of chain index array */

	int sorted_offsets; /* if chains are received sorted from kernel,
			     * then the offsets are also sorted. Says if its
			     * possible to bsearch offsets using chain_index.
			     */

	STRUCT_GETINFO info;
	STRUCT_GET_ENTRIES *entries;
};
```
其中entries会指向一段大小为sizeof(STRUCT_GET_ENTRIES) + size的内存。

然后在函数alloc_handle()外面再对xtc_handle h进行一些填充，比如把sockfd填成刚才的rawsocket的raw,info填成刚才的info。

4. 调用getsockopt(h->sockfd, TC_IPPROTO, SO_GET_ENTRIES, h->entries)从内核获得binary blob, 结果保存在h->entries中

5. 调用parse_table(h)把h->entries中的binary blob进行解析，解析结果在xtc_handle h中的链表中。(5个chain在一个链表中。 5个chain中的规则分别又在5个链表中)

6. 返回xtc_handle h。

#### TC_APPEND_ENTRY/iptc_append_entry(const IPT_CHAINLABEL chain,const STRUCT_ENTRY *e,struct xtc_handle *handle)函数

把STRUCT_ENTRY/ipt_entry对应的规则添加到xtc_handle中的指定的chain中。 

里面的流程主要是一些链表操作。还涉及到一些优化，比如链表有索引什么的。

#### TC_COMMIT/iptc_commit(struct xtc_handle *handle)
把xtc_handle中的规则编译成binary blob写回到内核中。 主要过程：

1.调用iptcc_compile_table_prep()计算生成的binary blob大小。

2.根据刚才的大小，分配一个STRUCT_REPLACE/ipt_replace结构体repl

```
struct ipt_replace {
	/* Which table. */
	char name[XT_TABLE_MAXNAMELEN];

	/* Which hook entry points are valid: bitmask.  You can't
           change this. */
	unsigned int valid_hooks;

	/* Number of entries */
	unsigned int num_entries;

	/* Total size of new entries */
	unsigned int size;

	/* Hook entry points. */
	unsigned int hook_entry[NF_INET_NUMHOOKS];

	/* Underflow points. */
	unsigned int underflow[NF_INET_NUMHOOKS];

	/* Information about old entries: */
	/* Number of counters (must be equal to current number of entries). */
	unsigned int num_counters;
	/* The old entries' counters. */
	struct xt_counters *counters;

	/* The entries (hang off end: not really an array). */
	struct ipt_entry entries[0];
};
```
其中最重要的是后面的struct ipt_entry entries，这里将要保存的是规则的binary blob。

其他的一些属性：

num_entries:规则数量，由iptcc_compile_table_prep计算出。
size:规则对应的binaryblob总大小，由iptcc_compile_table_prep计算出。

num_counters和valid_hooks，直接把info中的信息填回去。

3. 调用iptcc_compile_table(handle, repl);把xtc_handle handle中的链表编译成binary blob，保存到repl中。

基本上是前面的parse_table()的逆操作，只不过parse_table是在xtc_handles上原地进行，iptcc_compile_table()是把生成的binary blob保存到新结构repl中。

4. 调用 setsockopt(handle->sockfd, TC_IPPROTO, SO_SET_REPLACE, repl,sizeof(*repl) + repl->size)把前面填好的STRUCT_REPLACE/ipt_replace结构体repl写回内核中。

5. 剩下的还有一些count相关的计算，最后调用setsockopt(handle->sockfd, TC_IPPROTO, SO_SET_ADD_COUNTERS,newcounters, counterlen)把counter计数增加到内核中，跟实现端口转发关系不大，没仔细看。


## 参考资料

### netfilter

https://www.ibm.com/developerworks/cn/linux/l-ntflt/index.html

https://www.digitalocean.com/community/tutorials/a-deep-dive-into-iptables-and-netfilter-architecture

### libiptc
https://www.tldp.org/HOWTO/Querying-libiptc-HOWTO/index.html   (备用链接：ftp://ftp.iitb.ac.in/LDP/en/Querying-libiptc-HOWTO/Querying-libiptc-HOWTO-single.html)

https://bani.com.br/2012/05/programmatically-managing-iptables-rules-in-c-iptc/

http://wiki.tldp.org/iptc%20library%20HOWTO