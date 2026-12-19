# Linux笔记

# 一、基本指令

## 1、跳转 cd

cd 文件夹

cd .. 上一级

cd \~ 家目录

## 2、 显示 ls

ls 显示文件夹内信息

ls -l 显示文件夹内详细文件信息 long

ls -a 显示文件夹内隐藏文件信息 all

## 3、当前目录 pwd

pwd 显示当前目录 print working directory

## 4、创建文件夹 mkdir

mkdir dir 创建目录

mkdir -p dir1/dir2/dir3 创建多级目录 parents

## 5、创建文件 touch

touch file.txt 创建目录

# 二、复制删除移动

## 1、复制 cp

cp a b a文件复制给b

cp -r dir1 dir2 文件夹递归复制

## 2、移动 mv

mv a b 把a移到b/命名为b

## 3、删除 rm

rm file 删除文件

rm -r dir 删除文件夹

rm -rf dir 强制删除

# 三、查看、写入、搜索

## 1、写入 echo

echo ‘text’ > file 写入文件，覆盖原文

echo ‘text‘ >> file 追加到末尾

## 2、查看 cat less

cat file 查看短文件

less file 查看长文件

<span style="color: rgb(5, 162, 239);">空格   下一页</span>

<span style="color: rgb(5, 162, 239);">b      上一页</span>

<span style="color: rgb(5, 162, 239);">/关键词 搜索</span>

<span style="color: rgb(5, 162, 239);">n      下一个结果</span>

<span style="color: rgb(5, 162, 239);">q      退出</span>

## 3、查看头尾 head tail

head/tail -n 5 file 查看头尾5行

tail -f train.log 查看实时日志

## 4、 搜索内容 grep

grep ‘error’ file 在file中查找‘error’

grep -i ‘error’ file 忽略大小写

grep -n ‘error’ file 显示行号

grep -r ‘error’ dir 递归查找目录

## 5、搜索文件 find

find 文件夹 -name ‘\*.txt’ 查找.txt文件

find 文件夹 -type d -name ‘imagesTr’ 查找目录

# 四、权限

```
rw-r--r--
读4
写2
执行/进入1
```

## 1、修改权限 chmod
u 所有者 g 用户组 o 其他用户 a 全部
+添加

chmod +x 文件 添加权限x

chmod val 文件 设置权限

644 = rw-r--r--

# 五、进程与系统资源

## 1、查看进程 ps
a 表示显示其他用户的进程
u 表示以用户相关的详细格式显示
x 表示包括没有终端的进程

ps aux 查看所有进程 process status

ps aux | grep ‘\[n]nUNet’ 查看所有进程->管道->查找nnUNet进程

-e 表示显示所有进程
-o 来自 output format，表示自定义输出格式

ps -eo user,pid,ppid,%cpu,%mem,%etime,stat,cmd | grep nnUNet

user   用户名
pid    当前进程编号
ppid   父进程编号
%cpu   CPU 使用率
%mem   内存使用率
etime  已运行时间
stat   进程状态
cmd    启动命令

## 2、查看CPU内存进程 top

top

htop

## 3、查看gpu nvidia-smi

nvidia-smi

## 4、查看内存 free

free -h

## 5、查看磁盘空间 df

df -h disk free

## 6、查看文件夹占用空间 du

du -sh 文件夹

## 7、停止进程 kill

kill PID 正常停止

kill -9 PID 强制停止

## 六、远程、打包

## 1、远程登陆 ssh

<span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(235, 238, 242);">ssh -p 2222 user@host</span></span>

## 2、跨机器复制文件 scp

```
# 本地传到远程
scp file.txt user@192.168.1.10:/home/user/

# 远程下载到本地
scp user@192.168.1.10:/home/user/file.txt ./

# 传整个目录加 -r
scp -r mydir user@192.168.1.10:/home/user/
```

## 3、HTTP请求下载 curl

```
curl https://example.com              # 直接输出网页内容
curl -O https://example.com/file.zip  # 下载并保留原文件名
curl -o newname.zip https://...       # 下载并重命名
curl -I https://example.com           # 只看响应头
curl -X POST -d "a=1&b=2" https://... # 发 POST 请求
```

## 4、请求下载 wget

```
wget https://example.com/file.zip
wget -c https://example.com/file.zip   # 断点续传
wget -r -np https://example.com/dir/   # 递归下载目录
```

<span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">比 curl 更“下载器”一点，支持断点续传、递归下载。</span></span>

## 5、打包/解包 tar

| **<span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">选项</span></span>** | **<span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">含义</span></span>**            |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `c`                                                                                                            | <span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">create 创建</span></span>         |
| `x`                                                                                                            | <span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">extract 解压</span></span>        |
| `t`                                                                                                            | <span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">list 列出</span></span>           |
| `z`                                                                                                            | <span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">gzip 压缩</span></span>           |
| `v`                                                                                                            | <span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">verbose 显示过程</span></span>      |
| `f`                                                                                                            | <span style="color: rgb(15, 17, 21);"><span style="background-color: rgb(255, 255, 255);">file 指定文件名（必须放最后）</span></span> |


```
# 打包压缩
tar -czvf archive.tar.gz mydir/

# 解压
tar -xzvf archive.tar.gz

# 只看内容不解压
tar -tzvf archive.tar.gz
```

## 6、打包/解包 zip/unzip

```
zip -r archive.zip mydir/    # 压缩
unzip archive.zip            # 解压
unzip -l archive.zip         # 只看内容
```
