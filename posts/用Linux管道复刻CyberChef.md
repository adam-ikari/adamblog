---
title: 用 Linux 管道复刻 CyberChef
description: base64、xxd、iconv、openssl、jq、date 这些现成命令用管道串起来，就是命令行版的 CyberChef 配方
tags: [Linux, shell, CyberChef, 编码解码]
category: Linux
date: 2026-10-14
---

# 用 Linux 管道复刻 CyberChef

CyberChef 值钱的地方有两处：把算子拖到链上立刻看到结果，以及贴一段文本进去它能猜出这是什么编码。前者其实不用装任何东西，Linux 每个发行版都自带了答案，那些算子本来就是一个一个的命令行程序，CyberChef 的配方链翻译过来就是管道 `|`。后者没法白捡，得靠你自己辨认字串的字形，文章最后给一张对照表。

做这件事的动力很实际。CyberChef 住在浏览器里，两种场合够不着：一种是内网服务器、测评机这类连不上外部的环境，另一种是你想批量处理两百个样本，或者把某一步解码固化进脚本。网页贴两百次是体力活，写进循环是一行。

文中所有命令都在我自己的机器上跑过才写下来，环境是 GNU coreutils 8.32、jq 1.6、OpenSSL 3.0.2。macOS 自带的 BSD 版 `base64`、`date` 参数不一样，别照搬。

## 先把字节流这件事说清楚

管道传的是字节，不是你以为的文本。后面一半的坑都跟这句话有关，所以先立两条规矩。

第一条，别用 `echo` 喂数据，用 `printf`。echo 永远在末尾补一个换行符：

```bash
$ printf 'hello' | base64 -w0
aGVsbG8=
$ echo 'hello' | base64 -w0
aGVsbG8K
```

同一个 `hello`，结果差出最后一个 `K`，它就是那个换行符编出来的。CyberChef 收到的就是你贴进去的字符，不多一个。单层链你一眼能看出不对，四层链错误要到最末端才露头，那时你不会怀疑第一步。两条哈希也能感受同样的差别：

```bash
$ printf 'hello' | sha256sum
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -
$ echo 'hello' | sha256sum
5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03  -
```

第二条，`base64` 默认每 76 列折行，输出是多行文本。要贴进 URL、配置或者跟别处比对，加 `-w0` 逼成单行；轮到自己解码时，`-i` 可以让它容忍复制粘贴带进来的杂字符。

## base64 与十六进制

### base64 和它的 URL 安全变体

正反对转各一条命令：

```bash
$ printf 'hello' | base64 -w0
aGVsbG8=
$ echo 'aGVsbG8=' | base64 -d
hello
```

JWT、URL 里用的是变体字母表，`+` 和 `/` 换成 `-` 和 `_`，末尾的 `=` padding 常常被整个丢掉。GNU base64 没有直接支持这个变体的开关，用 `tr` 换字符集就行：

```bash
# 编码：标准 base64 → urlsafe
$ printf 'wb0A~\xff' | base64 -w0 | tr '+/' '-_' | tr -d '='
d2IwQX7_

# 解码：urlsafe → 标准 base64
$ printf 'd2IwQX7_' | tr '_-' '/+' | base64 -di 2>/dev/null | xxd
00000000: 7762 3041 7eff                           wb0A~.
```

末尾那个 `.` 是 `\xff`，不可打印字符在 xxd 的 ASCII 栏里就这么显示。

解码这里有个坑值得单说：去掉 padding 的串，长度不是 4 的倍数，GNU base64 会在 stderr 报 `base64: invalid input`，加了 `-i` 也照报。但数据一个不少，结果是对的。第一次遇到我以为是串解错了，来回验证半天。看到报错先看 stdout，别慌。

### xxd 管十六进制

调试 charcode、内存转储这类东西，最后都要落到字节。`xxd` 默认输出带地址和 ASCII 栏：

```bash
$ printf 'hello' | xxd
00000000: 6865 6c6c 6f                             hello
```

纯 hex 流用 `-p`，反向还原用 `-r -p`：

```bash
$ printf 'hello' | xxd -p
68656c6c6f
$ echo '68656c6c6f' | xxd -r -p
hello
```

JS 的 `charCodeAt` 拼出来的十六进制串，正好就是 `xxd -r -p` 吃的格式。注意 `-p` 输出每 60 列折行，后面继续接管道没问题，肉眼比对时留意换行。想看二进制位则有 `-b`：

```bash
$ printf 'hi' | xxd -b
00000000: 01101000 01101001                                      hi
```

## 字符集、URL 与时间戳

### iconv 转码

GBK 文件转 UTF-8：

```bash
$ iconv -f GBK -t UTF-8 gbk.txt > utf8.txt
```

反过来的问题更有意思：一段来路不明的中文文本，怎么知道它是什么编码？`file` 指望不上。我把"中文测试"转成 GBK 后跑 `file -i`，它回我 `charset=iso-8859-1`，南辕北辙。能用的是试错，GBK 字节流拿去按 UTF-8 解多半会撞出非法序列：

```bash
$ iconv -f GBK -t UTF-8 mystery.bin > /dev/null && echo "像 GBK"
```

不报错就大概率猜对，报错就换下一个候选。`iconv -l` 能列出所有支持的编码名。

### URL 编解码

编码交给 jq 的 `@uri`，`-R` 按行读原始文本：

```bash
$ printf 'a b&c' | jq -rR '@uri'
a%20b%26c
```

解码没有现成开关，好在 bash 的字符串替换能顶上：把所有 `%` 换成 `\x`，再让 `printf` 的 `%b` 把这些十六进制转义还原成字节：

```bash
$ s='hello%20world%26%3D'
$ printf '%b\n' "${s//%/\\x}"
hello world&=
```

多字节也走得通，`%E4%B8%AD` 经这一步出来的是连续的 UTF-8 字节，终端直接显示"中"。表单编码里空格是 `+` 不是 `%20`，解码前记得先 `tr '+' ' '`。

### date 双向转时间戳

时间戳转人话：

```bash
$ date -d @1234567890
Sat Feb 14 07:31:30 AM CST 2009
```

人话转时间戳：

```bash
$ date -d "2024-10-31 08:00" +%s
1730332800
```

两个坑。一是位数，13 位是毫秒，`date` 不认，先除以 1000：

```bash
$ date -d @$((1791994495591 / 1000))
```

二是时区。上面那条 `date -d "..." +%s` 按本地时区解释输入，北京时间下跑出来 1730332800，同一句在 UTC 机器上是另一个数。想把时区写死，直接标在字符串里：

```bash
$ date -d "2024-10-31 08:00 UTC" +%s
1730361600
```

两个数差 28800，正好八小时。取当前秒数用 `date +%s`，要毫秒加 `%3N`。

## 哈希与 AES

### 摘要命令多出来的两个字符

`sha256sum`、`md5sum` 的输出是"哈希 + 两个空格 + 文件名"，从 stdin 读时文件名是个孤零零的 `-`。跟 CyberChef 对结果时把它剥掉：

```bash
$ printf 'hello' | sha256sum | cut -d' ' -f1
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
```

需要 MD5 家族之外的算法（ripemd 之类），openssl 全有：

```bash
$ printf 'hello' | openssl dgst -md5 | awk '{print $2}'
```

算法选用上没什么悬念：判断文件损坏、去重，MD5 够用；签名和口令存储别碰它。

### openssl enc 做对称加解密

口令加密 AES-256-CBC，`-a` 让输出直接是 base64，`-A` 压成单行：

```bash
$ printf 'secret message' | openssl enc -aes-256-cbc -pbkdf2 -salt -pass pass:key123 -a -A
U2FsdGVkX1+dUp4hwRMYKOzdq74AllwGhY1O7+8h5qU=
```

每次跑这行输出都不同，因为 `-salt` 会随机生成盐放在头部（`U2FsdGVkX1` 开头就是 base64 后的 "Salted__" 魔数）。不加盐的话，同样口令同样明文密文恒定，模式全暴露在外。

解密是加 `-d`，参数一一对上：

```bash
$ openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:key123 -a -in enc.txt
secret message
```

这里最容易踩的是密钥派生方式。`-pbkdf2` 决定口令怎么变成密钥，不加它，openssl 退回老的 EVP_BytesToKey（单轮 MD5）。两边参数不一致，报 bad decrypt，解不开。别人生成的密文，第一下排查就试加不加 `-pbkdf2` 两种组合。

口令写进 `pass:` 会留在 shell 历史里，同机器上任何用户 `ps` 一眼就看到。共享环境改用 `-pass file:./keyfile`，或者 `read -s` 现场输入。

::: warning
AES-CBC 只提供机密性不提供完整性，密文被人改动未必解得报错。要紧校验的场景，CyberChef 里同样流行 HMAC 这一步，终端对应 `openssl dgst -sha256 -hmac 密钥`。
:::

## 用 jq 接住中间结果

编码解码场景里，JSON 是最常见的容器。`jq -r` 去掉引号输出字段值，后面直接续解码命令：

```bash
$ echo '{"data":{"token":"YWJj"}}' | jq -r .data.token | base64 -d
abc
```

管道的好处就在这：每个命令只干一件事，字段提取、base64、hex 这些环节之间不需要任何胶水代码。XML 的对应物是 xmlstarlet，我工作里碰得少，就此略过。

## 把操作串成配方

CyberChef 的核心体验是算子堆叠。终端里手写链子当然也行，天天用的话，值得把常用操作登记进一个函数，按名字点菜：

```bash
chef() {
  local pipeline="cat" o
  for o in "$@"; do
    case "$o" in
      b64e)   pipeline="$pipeline | base64 -w0" ;;
      b64d)   pipeline="$pipeline | base64 -di" ;;
      hexe)   pipeline="$pipeline | xxd -p" ;;
      hexd)   pipeline="$pipeline | xxd -r -p" ;;
      gzip)   pipeline="$pipeline | gzip -c" ;;
      gunzip) pipeline="$pipeline | zcat" ;;
      rot13)  pipeline="$pipeline | tr A-Za-z N-ZA-Mn-za-m" ;;
      sha256) pipeline="$pipeline | sha256sum | cut -d' ' -f1" ;;
      urlenc) pipeline="$pipeline | jq -rR '@uri'" ;;
      *) printf "未知操作: %s\n" "$o" >&2; return 1 ;;
    esac
  done
  eval "$pipeline"
}
```

存进 `~/.bashrc`，source 一下就能用：

```bash
$ printf 'hello' | chef b64e b64d
hello
$ printf 'abc' | chef gzip b64e b64d gunzip
abc
$ printf 'hello' | chef b64e hexe
614756736247383d
$ printf 'a b&c' | chef urlenc
a%20b%26c
```

函数里确实用了 `eval`，说清楚它的风险边界：拼进命令行的只有 case 里写死的固定映射，数据本身全程走管道，不会被求值。只要 op 名字来自你自己的调用，就没有注入面；要是写脚本把外部输入当参数传给 chef，那不行。

它的短板也明说：中间结果不可见，第五层出错时你看不到每一环的输出。CyberChef 右栏逐段预览的体验，终端没有廉价替代。真要逐环看，就手动拆开一段段跑。

### 一个实战：拆 JWT

JWT 是点分三段，中间段 payload 用 urlsafe base64，没有 padding。签名段验签需要服务端密钥，本地能做的只有把 payload 解出来看内容：

```bash
$ echo "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhZGFtIiwiZXhwIjoxNzMwMzcxMjAwfQ.fakesig" \
    | cut -d. -f2 | tr '_-' '/+' | base64 -di 2>/dev/null | jq .
{
  "sub": "adam",
  "exp": 1730371200
}
```

`cut -d. -f2`、`tr`、`base64 -di`、`jq`，四段全是本文出现过的零件。这就是管道版配方的实际样子：没有拖拽界面，但每一环是什么、数据流到哪，都写在明面上。

## 自动识别只能靠表

剩下没复刻成的，是 CyberChef 输入框旁边那个 magic。它没有对应的单条命令，只能靠字形特征人工判断，下面这张表当排查顺序用：

| 字形特征 | 大概率是 | 先试 |
|---|---|---|
| 结尾一个或两个 `=`，字符集 `[A-Za-z0-9+/]` | base64 | `base64 -di` |
| 只有 `[A-Za-z0-9-_]`，无 `=` | urlsafe base64 | `tr '_-' '/+' \| base64 -di` |
| 纯 0-9a-f 且长度为偶数 | hex | `xxd -r -p` |
| 连续 `%XX`，可能混 `+` | URL 编码 | `printf '%b'` 替换法 |
| 以 `eyJ` 开头、点分三段 | JWT | `cut -d. -f2` 后按 urlsafe 解 |
| 十位或十三位纯数字 | Unix 时间戳 | `date -d @` |
| 中文全是生僻字 | 字符集不对 | `iconv -f GBK -t UTF-8` |

"先试"不是答案。hex 解开可能是又一层 base64，base64 解开可能是 gzip 的二进制，真正的判断发生在解开之后再看一眼字形。这个来回的过程，命令帮不了你，只能练。

## 收尾

不需要背下这些命令，做三件事就够了。把 `printf` 代替 `echo` 变成肌肉记忆，一半的坑到此为止。从上面的操作里挑出自己最高频的三五个组合，写成一行函数丢进 `~/.bashrc`。剩下记不住的场景，回到这张字形对照表，从"像什么"出发试。

CyberChef 适合探索和玩，管道适合重复和批量。哪个快用哪个，而终端这条路的开销只有第一次。
