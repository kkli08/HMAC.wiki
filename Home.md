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
### What Is a Block Cipher?
* As the name would imply, a block cipher is one that allows you to use a key to encrypt data in big ol’ groups (blocks) of a pre-determined size (such as 128 bits, 256 bits, etc.). So, what this does is allow you to encrypt all the data in a block as a single unit.
![image](https://github.com/kkli08/HMAC/assets/77185597/a81bba08-6212-4e3c-bfa0-22ee5e8b692f)
![image](https://github.com/kkli08/HMAC/assets/77185597/c8bbb62a-b9fe-4fa6-8e48-ffff03dd94b1)
```
Examples of Block Ciphers
* Data Encryption Standard (DES),
* Triple DES (3DES or TDEA),
* Advanced Encryption Standard (AES),
* International Data Encryption Algorithm (IDEA),
* Blowfish,
* Twofish, and
* RC5
```
### What Is a Stream Cipher?
* A stream cipher is a cipher that encrypts (and decrypts) with the flow — the data flow, that is. Unlike block ciphers, which require the formation of blocks prior to encryption, stream ciphers encrypt data in long, pseudorandom streams. Basically, this means you can process one bit of data at a time instead of waiting for a data block to form.

Two types of stream ciphers:
* **Synchronous stream ciphers** (aka key auto-key, or KAK) — These types of ciphers generate keystreams independently of any previous plaintext or ciphertexts.
* **Self-synchronizing stream ciphers** (aka asynchronous stream ciphers, ciphertext autokey or CTAK) — These ciphers, on the other hand, rely on previous ciphertext bits to generate keystreams.

![image](https://github.com/kkli08/HMAC/assets/77185597/66994acd-b0ae-4d49-b29b-2eb2d741ff4d)

Let’s consider an alternative phrase to the example we used earlier: “For the Horde!” (See? I haven’t forgotten you guys.) The binary version of this plaintext message would look like this:

0100011001101111011100100010000001110100011010000110010100100000010010000110111101110010011001000110010100100001

So, if we use a stream cipher to encrypt the message, we’ll do so one bit at a time. So, the plaintext data would be broken down into individual bits, which would look something like this:

![image](https://github.com/kkli08/HMAC/assets/77185597/ae5c0d5f-750d-42ef-8161-569be5fb05db)

Once you have your keystream, you XOR the pseudorandom bits with the binary of your plaintext message. Thinking back to the XOR table from earlier, this means that if the first bit of the plaintext message was 1 and the first bit for the keystream was a 0, then the output would be a 1. If the second bit of the plaintext message was another 1 and the first bit of the keystream was also a 1, then the output would also be a 0. 

Stream algorithms are faster and more efficient than block ciphers because they’re encrypting only one bit of data at a time into individual symbols rather than entire blocks. So, they’re better suited for devices that have fewer resources. Also, as a result of this single-bit-of-data approach, it means that if there’s an error in one symbol, it’ll be less likely to affect the next. However, some stream ciphers are vulnerable to bit-flipping attacks and key reuse attacks.

A very basic example of a stream cipher is the Caesar cipher, which is a cipher that that substitutes one character with another individually. 

```
Examples of Stream Ciphers
Salsa20 (software and hardware implementations),
ChaCha20 (the modified version of Salsa20; ChaCha20 is supported in TLS 1.3,
RC4 (for wireless networks), and
A5 (for GSM cellular networks).
```

[cite](https://www.thesslstore.com/blog/block-cipher-vs-stream-cipher/)

## Reference
[Secure Hashing Algorithm (SHA) - Computerphile](https://www.youtube.com/watch?v=DMtFhACPnTY)

[detailed explained (SHA)](https://www.youtube.com/watch?v=JViXozmJnSk)

[SHA read --> truely useful explanation](https://brilliant.org/wiki/secure-hashing-algorithms/#:~:text=Secure%20Hash%20Algorithms%2C%20also%20known,modular%20additions%2C%20and%20compression%20functions.)

[Securing Stream Ciphers (HMAC) - Computerphile](https://www.youtube.com/watch?v=wlSG3pEiQdc)

[UWaterloo - Design of Stream Cipher](https://uwaterloo.ca/communications-security-lab/sites/ca.communications-security-lab/files/uploads/files/uestc-shortcourse.pdf)
