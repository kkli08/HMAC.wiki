## SHA
![image](https://github.com/kkli08/HMAC/assets/77185597/a5dc21b7-53c4-4e3c-be3d-f4727f3de02f)

```c

input string --> padding (binary) 
(Message length at the end 128 bits hexa decimal) 
896 + 126 = 1024 (SHA512)
<----M1----> <----M2----> <----M3---->
  1024 bits   1024 bits     1024 bits
     |
     F
```

## Cipher
![image](https://github.com/kkli08/HMAC/assets/77185597/26a3a187-ced0-4ea9-8351-6487f35283f2)

## Reference
[Secure Hashing Algorithm (SHA) - Computerphile](https://www.youtube.com/watch?v=DMtFhACPnTY)

[detailed explained (SHA)](https://www.youtube.com/watch?v=JViXozmJnSk)

[SHA read --> truely useful explanation](https://brilliant.org/wiki/secure-hashing-algorithms/#:~:text=Secure%20Hash%20Algorithms%2C%20also%20known,modular%20additions%2C%20and%20compression%20functions.)

[Securing Stream Ciphers (HMAC) - Computerphile](https://www.youtube.com/watch?v=wlSG3pEiQdc)

[UWaterloo - Design of Stream Cipher](https://uwaterloo.ca/communications-security-lab/sites/ca.communications-security-lab/files/uploads/files/uestc-shortcourse.pdf)
