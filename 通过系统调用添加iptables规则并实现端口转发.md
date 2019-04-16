### 编译运行

##### 修改地址端口(可选)
```
char my_ip[]="192.168.22.153";  //监听在哪个地址，写成0.0.0.0可表示监听在所有  
int my_port=8080;  //监听在哪个端口

char dst_ip[]="45.66.77.88";   //目标地址
int dst_port=80;   //目标端口，也就是表示把前面监听的端口转发到目标地址的哪个端口。
```
##### 编译
进入iptc_test文件夹，运行make。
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