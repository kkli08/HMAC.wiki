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


## HMAC
```
HMAC = hashFunc(secret key + message)
```
[HMAC explained](https://www.youtube.com/watch?v=MKn3cxFNN1I)

**Secret Key**
* In the HMAC process, cryptographic keys play a crucial role. The operation begins when both the sender and receiver of a message agree on a secret key. This key will be used in the hashing process, ensuring that both parties can verify the authenticity of the message. The secret key is combined with the original message to create a hash.

* The secret key is not directly hashed with the message but is used in a more complex process involving a combination of XOR operations and hash functions. This ensures that even if an attacker knows the hash function used, they cannot generate the correct HMAC without the correct secret key.

**Hash Function**
* The hash function is a crucial part of the HMAC process. Once combined with the secret key, the hash function is applied to the resulting message. This hash function can be any cryptographic hash function, such as MD5 or SHA-1. The output of the hash function is a fixed-size string of bytes—the final HMAC.

* The hash function performs one-way encryption, meaning that once the message has been hashed, it cannot be unhashed. This process ensures data integrity, as any change in the message or the key will result in a different hash, allowing for easy detection of tampering.

![image](https://github.com/kkli08/HMAC/assets/77185597/b99b2488-62b3-48ce-8675-c4d69ea73e91)
Using key K (0 < K < b), K+ is generated by padding O’s on left side of key K until length becomes b bits. The reason why it’s not padded on right is change(increase) in the length of key. b bits because it is the block size of plain text. There are two predefined padding bits called ipad and opad. All this is done before applying hash function to the plain text message. 


The ipad (inner pad) is **a sequence of bytes used to XOR with the secret key before hashing the message**. The opad (outer pad) is another sequence of bytes used to XOR with the secret key **after** hashing the message.

```
 ipad - 00110110 
 opad - 01011100
```
![image](https://github.com/kkli08/HMAC/assets/77185597/4126a7c7-c7bd-4313-b0df-885e2861be4f)

**Now we have to calculate S bits** 
* K+ is EXORed with ipad and the result is S1 bits which is equivalent to b bits since both K+ and ipad are b bits. We have to append S1 with plain text messages. Let P be the plain text message. 
* S1, p0, p1 upto Pm each is b bits. m is the number of plain text blocks. P0 is plain text block and b is plain text block size. After appending S1 to Plain text we have to apply HASH algorithm (any variant). Simultaneously we have to apply initialization vector (IV) which is a buffer of size n-bits. The result produced is therefore n-bit hashcode i.e H( S1 || M ). 
* Similarly, n-bits are padded to b-bits And K+ is EXORed with opad producing output S2 bits. S2 is appended to the b-bits and once again hash function is applied with IV to the block. This further results into n-bit hashcode which is H( S2 || H( S1 || M )). 

**Summary**
1. Select K. If K < b, pad 0’s on left until k=b. K is between 0 and b ( 0 < K < b )
2. EXOR K+ with ipad equivalent to b bits producing S1 bits.
3. Append S1 with plain text M
4. Apply SHA-512 on ( S1 || M )
5. Pad n-bits until length is equal to b-bits
6. EXOR K+ with opad equivalent to b bits producing S2 bits.
7. Append S2 with output of step 5.
8. Apply SHA-512 on step 7 to output n-bit hashcode.

HMAC (Hash-based Message Authentication Code) is a one-way process, and the hashing itself is indeed one-way. This means that once data is hashed, it cannot be 'unhashed' or decoded back to its original form. The purpose of HMAC is not to encode or encrypt data for the purpose of decoding or decrypting it later, but rather to verify the **integrity** and **authenticity** of the data.

Here's how HMAC is typically used in a scenario with a sender and receiver:

1. **Creation of HMAC**: The sender has some data (like a message or file) that they want to send securely. They use a secret key (known only to them and the intended receiver) and an HMAC algorithm to generate a hash of their data.

2. **Sending Data**: The sender transmits the original data along with the HMAC.

3. **Verification by Receiver**: Upon receiving the data and the HMAC, the receiver, who also knows the secret key, performs the same HMAC operation on the received data using the same secret key.

4. **Comparing HMACs**: The receiver then compares the HMAC they computed with the HMAC they received from the sender. If the two HMACs match, it verifies that the data has not been altered in transit (integrity) and that the sender is who they claim to be (authenticity), assuming only the sender and receiver know the secret key.

This process relies on the cryptographic strength of the hash function and the secrecy of the key. It's important to note that HMAC doesn't hide or encrypt the original data. If confidentiality (privacy of the message content) is also required, the data should be encrypted using a suitable encryption algorithm before being sent, in addition to being authenticated with HMAC.

## Integrity and Authenticity
Integrity and authenticity are key concepts in information security, particularly when discussing the protection and trustworthiness of data. Here's what they each stand for:

1. **Integrity**: This refers to the assurance that data has not been altered in an unauthorized manner from its original form. Data integrity is crucial in many contexts, such as financial transactions, legal documents, and scientific research, where any unauthorized change, whether accidental or malicious, could lead to incorrect decisions, misinterpretations, or fraudulent activities. For example, if you receive an email that has been tampered with during transit, its integrity has been compromised. Mechanisms like cryptographic hash functions and HMAC are used to ensure data integrity.

2. **Authenticity**: Authenticity is about verifying the genuineness of data. It answers the question, "Did this data really come from the claimed source?" In the context of communication or data exchange, authenticity ensures that the data was indeed sent by the purported sender and not an imposter. This is crucial in preventing identity spoofing or masquerading attacks. For instance, when a bank sends you a notification, authenticity measures ensure that the message is genuinely from the bank and not from a malicious actor pretending to be the bank. Digital signatures and HMAC (when a shared secret key is used) are common methods to assure authenticity.

Both integrity and authenticity are vital for maintaining the trustworthiness and security of data in digital communications and storage. They help in ensuring that the data received is exactly what was sent and that it indeed comes from a legitimate source, which is fundamental in many security protocols and applications.

## Reference
[Secure Hashing Algorithm (SHA) - Computerphile](https://www.youtube.com/watch?v=DMtFhACPnTY)

[detailed explained (SHA)](https://www.youtube.com/watch?v=JViXozmJnSk)

[SHA read --> truely useful explanation](https://brilliant.org/wiki/secure-hashing-algorithms/#:~:text=Secure%20Hash%20Algorithms%2C%20also%20known,modular%20additions%2C%20and%20compression%20functions.)

[Securing Stream Ciphers (HMAC) - Computerphile](https://www.youtube.com/watch?v=wlSG3pEiQdc)

[UWaterloo - Design of Stream Cipher](https://uwaterloo.ca/communications-security-lab/sites/ca.communications-security-lab/files/uploads/files/uestc-shortcourse.pdf)
