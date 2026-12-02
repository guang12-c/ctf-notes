---
date: 2026-12-02 21:20:00
slug: php-md5-two-gates
categories:
  - PHP
  - Web
  - SQL注入
  - 弱类型
---

# 两道 md5 关卡：先过 `0e` 自指，再过 `ffifdyop`

> **题目类型**：PHP 弱类型比较 + `md5($pass, true)` 二进制注入
>
> **Flag**：`CTF2{49ab32f0-d1d7-41e5-9640-7a31c83274db}`

---

## 题目概述

**同一道题分两关：**

```
第一关  index.php            $fir == md5($fir)          → 0e 自指
第二关  TheFlagFi1e.php      登录框，注释“md5加密，很安全！” → ffifdyop
```

**两关都在讲“md5 不可靠”，但机理完全不同。**这篇把两关放在一起，正好对比。

---

## 第一关：`0e215962017`

### 源码

```php
<?php
    error_reporting(0);
    highlight_file(__FILE__);
    include_once 'flag.php';
    $fir = $_GET['fir'];
    if (isset($_GET['fir'])){
        if ($fir == md5($fir)){
            echo $flag1;
        }
    }
```

### Payload

```text
/?fir=0e215962017
```

### 原理

**`0e` 后面跟一串数字，是科学计数法：任何这样的字符串，数值上都是 0。**

```
fir       = 0e215962017
md5(fir)  = 0e291242476940776845150308577824
```

**两边都是“0 × 10ⁿ”，转成数字后都是 0，`0 == 0` 成立。**

**这题的特点在于“自指”：不只 md5 结果是 `0e` 形式，原文自己也得是。**能凑出来的极少，`0e215962017` 是最常用的一个。

---

## 第二关：`ffifdyop`

### 现象

**一个只有 `password` 一个参数的登录框，源码里藏着一句嘲讽：**

```html
<!--        md5加密，很安全！-->
```

### Payload

```text
password=ffifdyop
```

### 原理

**PHP 的 `md5()` 有两个模式：**

```php
md5("ffifdyop")        // 276f722736c95d99e921722cf9ed621c  （32 位十六进制）
md5("ffifdyop", true)  // "'or'6\xc9]\x99\xe9!r,\xf9\xedb\x1c" （16 字节原始二进制）
```

**第二个参数为 `true` 时，返回原始字节——里面就可能有引号。**

**前六个字节正好是 `'or'6`：**

```text
27 6f 72 27 36 ...
'  o  r  '  6
```

**拼进 SQL 后：**

```sql
SELECT * FROM users WHERE password = ''or'6\xc9...'
```

```sql
password = ''        ← 空
or '6\xc9...'        ← 非零字符串，布尔为真
```

**`'' or 非零字符串` 恒真 → 查出第一条用户 → 登录成功 → 拿到 flag。**

---

## 两关对比

| | 第一关 | 第二关 |
| --- | --- | --- |
| 漏洞位置 | `==` 弱类型比较 | SQL 字符串拼接 |
| 利用的 md5 特性 | 返回值是数字字符串 | `raw` 模式返回任意字节 |
| Payload | `0e215962017` | `ffifdyop` |
| 为什么生效 | `"0e..."` 被当成数字 0 | `'or'6` 闭合引号并恒真 |
| 修复 | 改成 `===` | 参数化查询 + 不用 raw 模式 |

**同一个 `md5` 函数，两种“不可靠”：一种是返回值的**类型**，一种是返回值的**字节内容**。**

---

| 写法 | 返回值 | 能不能利用 |
| --- | --- | --- |
| `md5($p)` | 32 位十六进制，只含 `0-9a-f` | 不能注 SQL，但可能被 `0e` 骗 |
| `md5($p, true)` | 16 字节原始二进制 | 可能含 `'`，可注 SQL |
| `$a == md5($a)` | — | 找一个自指 `0e` 值即可 |
| `$a === md5($a)` | — | 过不了 |

---

??? note "两个 payload 的原理验证"

    ```python
    import hashlib

    # 第一关：自指 0e
    s = "0e215962017"
    h = hashlib.md5(s.encode()).hexdigest()
    print("原文      :", s, "| 是 0e 形式:", s.startswith("0e") and s[2:].isdigit())
    print("md5(原文) :", h, "| 是 0e 形式:", h.startswith("0e") and h[2:].isdigit())
    print("数值比较   :", float(s) == float(h))

    # 第二关：raw 模式
    raw = bytes.fromhex(hashlib.md5(b"ffifdyop").hexdigest())
    print("ffifdyop 的 md5 原始字节:", raw)
    print("前六字节:", raw[:6])
    ```

??? note "这题踩的坑"

    **① 卡在第一关，用常见 0e 碰撞值**

    **`240610708`、`QNKCDZO` 那些是“两个不同原文的 md5 碰撞”用的。**这题比的是“原文 vs 自己的 md5”，**必须用自指值。**

    **② 第二关当成弱口令爆破**

    **登录框 + md5，很容易往爆破方向想。**但提示“md5加密”已经点明了：**问题出在 md5 的用法，不是密码强度。**

    **③ 试 `admin` / `password` 之类**

    **不报错的响应和报错响应长度不同，容易误判成“差一点就中”。**实际那只是页面渲染差异，**真正的信号是浏览器弹窗内容变了。**

    **④ 以为 `md5(..., true)` 很罕见**

    **很多老代码为了省存储用 raw 模式，这不是刻意为之的漏洞，是“图省事”留下的。**
