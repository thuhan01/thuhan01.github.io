---
title: ' hackvohantienBIDV'
description: ''
date: '2026-12-14T15:38:10.995Z'
categories:
  - Writeup
writeup_group: CTF
writeup_subgroup: WannaGame Freshman 2026
tags:
  - Rev
  - Medium
cover: 'https://i.pinimg.com/736x/79/f8/12/79f81294cd18d71066a7132da0f7eece.jpg'
math: false
draft: false
author: Hân
---
#  hackvohantienBIDV

## Challenge description
> can you help me reverse this apk file ?

**Author:** vtnam
## Solution
![image](/images/post/2026/12/hackvohantienbidv-1797262766779-8p2oj.png)
Chương trình yêu cầu 3 byte đầu là `W1{` và byte cuối là `}`. Sau đó nó chia làm 2 phần ở giữa, 1 phần `8 bytes`.

`Part1[i] ^ key[i % (len(key))] = enc[i]` => `Part1[i] = enc[i] ^ key[i % (len(key))]`
```Python
enc =  [87, 8, 48, 88, 10, 2, 67, 1]
key = b"droid"
Part1 = ""

for i in range(8):
    Part1 += chr(key[i%5] ^ enc[i])
print(Part1)
```
Ta được nửa flag đầu: `3z_1nf1n`
```Java
    private static boolean checkPart2(Context context, String str) {
        return Base64.encodeToString(new StringBuilder(str).reverse().toString().getBytes(), 2).equals(context.getString(R.string.secret));
    }
```
Ta thấy họ lấy `base64` của nửa flag sau, `reverse` lại để nó bằng biến `secret`. 
![image](/images/post/2026/12/hackvohantienbidv-1797263267615-45fvq.png)
Vậy ta muốn lấy được nửa flag sau thì ta `reverse` biến `secret` lại, sau đó decode `base64` là ra.
![image](/images/post/2026/12/hackvohantienbidv-1797264505470-lu9tp.png)
nửa flag sau: `1t3_m0n3y`
flag: `W1{3z_1nf1n1t3_m0n3y}`

