---
title: hihihaha
description: ''
date: '2026-12-13T03:20:25.760Z'
categories:
  - Writeup
writeup_group: CTF
writeup_subgroup: WannaGame Freshman 2026
tags:
  - Rev
  - Easy
cover: https://i.pinimg.com/736x/79/f8/12/79f81294cd18d71066a7132da0f7eece.jpg
math: false
draft: false
author: Hân
---
# hihihaha

## Challenge description
> hihihihi, let's laugh out loud and get free points :)

**Author**: vtn
## Solution

```C++
int __cdecl main(int argc, const char **argv, const char **envp)
{
  int v4; // [esp-14h] [ebp-20h]
  int v5; // [esp-10h] [ebp-1Ch]
  int v6; // [esp+0h] [ebp-Ch] BYREF
  int *p_argc; // [esp+4h] [ebp-8h]

  p_argc = &argc;
  setvbuf(stdout, nullptr, 2, 0);
  puts("Supported authentication methods:");
  puts("1. Hard-coded password");
  puts("2. A group of numbers");
  puts("3. String");
  printf("Enter your choice: ");
  if ( __isoc99_scanf("%d", &v6, v4, v5) != 1 )
    return 1;
  getchar();
  switch ( v6 )
  {
    case 1:
      hardCode(p_argc);
      break;
    case 2:
      numberGroup(p_argc);
      break;
    case 3:
      string(p_argc);
      break;
    default:
      puts("Invalid choice!");
      break;
  }
  return 0;
}
```
Chương trình chia flag ra làm 3 phần.

**Phần 1:**
![image](/images/post/2026/12/hihihaha-1797132412469-06b6y.png)
Nó check xem chuỗi mình nhập vào có phải `Hello WanaW1n` không, nếu đúng thì nó sẽ in ra 1/3 flag đầu.
![image](/images/post/2026/12/hihihaha-1797132524622-er01u.png)
**Phần 2:**
```C++
int numberGroup()
{
  int v1; // eax
  int v2; // edx
  int v3; // eax
  int v4; // [esp-8h] [ebp-40h]
  int v5; // [esp-4h] [ebp-3Ch]
  _DWORD v6[7]; // [esp+Ch] [ebp-2Ch] BYREF
  int j; // [esp+28h] [ebp-10h]
  int i; // [esp+2Ch] [ebp-Ch]

  puts("Enter your 6 numbers (separated by a space):");
  for ( i = 0; i <= 5; ++i )
  {
    if ( __isoc99_scanf("%d", &v6[i], v4, v5) != 1 )
      return puts("Invalid input!");
  }
  if ( v6[0] <= 0 || v6[0] * v6[0] != 49 || v6[1] != 3 * v6[0] + 4 )
    return puts("Wrong numbers. Try again!");
  for ( j = 2; j <= 5; ++j )
  {
    if ( (j & 1) != 0 )
    {
      v2 = v6[j - 2] ^ v6[j - 1];
      v1 = 2 * v2;
    }
    else
    {
      v1 = v6[j - 1];
      v2 = 2 * v6[j - 2];
    }
    v6[6] = v2 + v1;
    if ( v2 + v1 != v6[j] )
      return puts("Wrong numbers. Try again!");
  }
  puts("Congratulation! You found the group of numbers!");
  v3 = mix_hash(v6, 24);
  return reveal(&arr_b, 14, v3, 2);
}
```
Chương trình bảo mình nhập vào 6 số, cách nhau bởi dấu cách.
![image](/images/post/2026/12/hihihaha-1797132755829-hw0xt.png)
Dòng này yêu cầu mình nhập vào  `v6[0] = 7`, `v6[1] = 3*7+4 = 25`. Vậy là mình đã có được 2 số ròi.
![image](/images/post/2026/12/hihihaha-1797132864031-ef69z.png)
Đoạn code này lặp từ thứ tự 2 đến 5, nếu i không chia hết cho 2 thì thực hiện điều 
kiện trên, chia hết cho 2 thì thực hiện điều kiện dưới.

Mình tính từng số nhé:

- `v6[2]` v1 = v6[1] = 25, v2 = 2*v6[0] = 14 => `v6[2] = 39`
- `v6[3]` v2 = 25^39 = 62, v1 = 124 => `v6[3] = 186`
- `v6[4]` v1 = 186, v2 = 2*39 => `v6[4] = 264`
- `v6[5]` v2 = 186^264 = 434, v1 = 868 => `v6[5] = 1302`

![image](/images/post/2026/12/hihihaha-1797133445241-u8z3j.png)
**Phần 3:**
![image](/images/post/2026/12/hihihaha-1797133499523-iw7hx.png)
![image](/images/post/2026/12/hihihaha-1797133925897-qnu6r.png)
Chương trình check `arr[i] = (input[i]^0x2f) - 17` => `input[i] = (arr[i] + 17) ^ 0x2f`
```python
arr = b"\x45\x2f\x49\xfe\x33\x30\x2f\x47\xfe\x36\x2f\x47\xfe\x4a\x2f\xfe\x4c\x39\x48\xfe\x30\x2f\x47\xfd"
input = ""
for i in range(24):
    input += chr((arr[i] + 17)^0x2f)
print(input)
```
Nó in ra `youĠknowĠhowĠtoĠrevĠnowġ`, sau nhiều lần nhập vào nhưng bất thành thì mình có hỏi btc, anh bảo cái đó là lỗi ký tự nên hãy thay nó bằng dấu cách. Vậy là mình đã có được 1/3 flag cuối. 
![image](/images/post/2026/12/hihihaha-1797133874662-i4uhg.png)
flag: `W1{hihi_haha_you_solved_it_do_you_find_reverse_funny??}`
