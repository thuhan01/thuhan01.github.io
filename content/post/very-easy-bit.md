---
title: Very easy bit
description: ''
date: '2026-12-13T07:53:19.881Z'
categories:
  - Writeup
writeup_group: CTF
writeup_subgroup: WannaGame Freshman 2026
tags:
  - Rev
  - Easy
cover: 'https://i.pinimg.com/736x/79/f8/12/79f81294cd18d71066a7132da0f7eece.jpg'
math: false
draft: false
author: Hân
---
# Very easy bit

## Challenge description
> In the kingdom of eternal night, love is not always TRUE. Sometimes, you just need to XOR the right heart.

**Author:** Kotoha
## Solution
```C++
int __fastcall main(int argc, const char **argv, const char **envp)
{
  char s[72]; // [rsp+0h] [rbp-50h] BYREF
  unsigned __int64 v5; // [rsp+48h] [rbp-8h]

  v5 = __readfsqword(0x28u);
  puts("=== VERY EASY BIT LOGIC ===");
  printf("Guess the flag: ");
  if ( fgets(s, 64, stdin) )
  {
    s[strcspn(s, "\n")] = 0;
    if ( (unsigned int)verify_flag(s) )
      puts("Flag is correct!");
    else
      puts("Wrong flag! See you next time!");
  }
  return 0;
}
```
```C++
__int64 __fastcall verify_flag(const char *a1)
{
  unsigned __int64 i; // [rsp+20h] [rbp-10h]

  if ( strlen(a1) != 31 )
    return 0;
  for ( i = 0; i < 0x1F; ++i )
  {
    if ( (unsigned __int8)quantum_entropy_layer((unsigned __int8)a1[i], (unsigned int)i) != ENCRYPTED_BLOB[i] )
      return 0;
  }
  return 1;
}
```
```C++
__int64 __fastcall quantum_entropy_layer(unsigned __int8 a1, char a2)
{
  unsigned __int8 v2; // al
  unsigned __int8 v3; // al
  char v5; // [rsp+10h] [rbp-8h]
  char v6; // [rsp+10h] [rbp-8h]

  v2 = mba_xor_3(a1, (unsigned __int8)((69 * a2 + 31) ^ (8 * a2)));
  v5 = (8 * v2) | (v2 >> 5);
  if ( (((a2 + 1) * a2) & 1) != 0 )
    v6 = mba_xor_3((unsigned __int8)~v5, (unsigned __int8)(13 * a2));
  else
    v6 = v5 + 90;
  v3 = mba_xor_3((unsigned __int8)(((unsigned __int8)(v6 - 90) >> 3) | (32 * (v6 - 90))), MASTER_KEY[a2 & 3]);
  return (unsigned __int8)mba_xor_3(v3, (unsigned __int8)((69 * a2 + 31) ^ (8 * a2)));
}
```
```C++
__int64 __fastcall mba_xor_3(unsigned __int8 a1, unsigned __int8 a2)
{
  return a2 & ~a1 | (unsigned int)(unsigned __int8)(~a2 & a1);
}
```
Theo mình được hint thì hàm `mba_xor_3` nó chỉ là một hàm `xor` bình thường.
Theo hàm `quantum_entropy_layer` thì:

- `v5 = (8 * v2) | (v2 >> 5);` bằng với `ROL(v2, 3)`
- Điều kiện `if ( (((a2 + 1) * a2) & 1) != 0 )` luôn luôn không xảy ra, nên chắc chắn nó sẽ thực hiện lệnh `else` ở dưới, nghĩa là `v6 = v5 + 90`
- => `v5 = v6 - 90`
- `(((unsigned __int8)(v6 - 90) >> 3) | (32 * (v6 - 90)))` bằng `(v5 >> 3) | (v5 << 5)` bằng `ROR(v5, 3). Mà `v5 = ROL(v2, 3)`.
- => `(((unsigned __int8)(v6 - 90) >> 3) | (32 * (v6 - 90))) = v2`. 
=> `v3 = v2 ^ Master_key[] = a1 ^ (69 * a2 + 31) ^ (8 * a2) ^ Master_key[]`.
- Mà hàm `return` về `v3 ^ (69 * a2 + 31) ^ (8 * a2) = a1 ^ Master_key[]`.

Vậy chỉ cần `input[i] ^ Master_key[i & 3] = Encrypted_blob[i]` là ra flag.
```python
encrypted_blob = b"\x44\x06\x39\x25\x66\x5a\x2b\x07\x7c\x42\x31\x36\x67\x40\x2b\x05\x7a\x50\x2a\x1d\x4c\x41\x23\x05\x76\x59\x36\x00\x7d\x52\x3f"
master_key = b"\x13\x37\x42\x69"
input = ""
for i in range(len(encrypted_blob)):
    input += chr(encrypted_blob[i] ^ master_key[i&3])
print(input) 
```
flag: `W1{Luminous_twilight_valentine}`
