# Terms and definitions

## Application Processor
### AP

## Authenticator

## Authenticator ID

i4R authenticator module provide authenticator ID to ensure unique and integrity. Authenticator ID = sensor UUID + i4R KeyCode where sensor UUID is burn in in sensor FT stage and i4R KeyCode is burn in to mobule in the module test phase. 

sensor UUID- only ensure unique
i4R KeyCode- ensure unique, integrity

## Authentication service

## CDF

CDF is Microsoft companion device framework. i4R module support CDF with the behavior of providing the CDF Token with the fingerprint verified.

## Certificates
### Digital certificates
证书是由证书签证机关（CA）签发的对用户的公钥的认证。证书的内容包括：电子签证机关的信息、公钥用户信息、公钥、权威机构的签字和有效期等等。目前，证书的格式和验证方法普遍遵循X.509国际标准。CA认证将文字转换成不能直接阅读的形式（即密文）的过程称为加密；将密文转换成能够直接阅读的文字（即明文）的过程称为解密。

## Certificate Authority
### CA

数字证书认证中心（Certificate Authority，CA），是负责发放和管理数字证书的权威机构，并作为受信任的第三方，承担公钥体系中公钥的合法性检验的责任。

## CPU Central Processing Unit
### CPU

## Crypto

一個完整的密碼系統亦應提供以下四種功能：
– 秘密性(Secrecy)：防止非法的接收者求得本文。
– 鑑定性(Authenticity)：確定資訊來源的合法性，亦即此資訊確實是由發送方所傳送。而非別人偽造，或利用以前的訊息來重送。
– 完整性(Integrity)：確定資訊沒有被有意或無意的更改，及被部分取代、加入或刪除等。
– 不可否認性(Non-repudiation)：發送方在事後，不可否認其傳送過之資訊。 

## Devices

设备为带有指纹传感器的智能设备，包括手机、笔记本、平板电脑等，可通过互联网与后台连接。

## Device ID

是对设备信息进行逻辑运算后得到的特征字符串，是用于判断唯一设备的要素，代表该设备的唯一性标识。设备ID应保证准确性和稳定性，在降低冲突的同时尽量降低漂移，可以采取多个标识组合拼接形成设备的唯一性标识的方式。

The unique Device ID = Smart device unqiue ID + Authenticator ID 


## Digital Signature

A method to ensure the truthiness and correctness of a information. A legal digital signature ensures the receivers with 3 information:

1. The [digital signature](#digital-signature)-ed information was created by the sender truly.
2. The sender can't deny the sending of the information to the receiver.
3. The information is not modified in the middle of transmission from the sender to the receiver.

## False Acceptance Rate
### FAR

## Fingerprint ID

The unique ID for the fingerprint in a device. Even remove and enroll the fingerprint will not have the same fignerprint ID. The fingerprint ID is the result of the process of fingerprint matching from the verifying fingerprint and stored fingerprint templates. If matched, then return the fingerprint template ID.

## False Rejection Rates
### FRR

## Fingerprint sensor
### FS

Capacity or optical IC or CMOS sensor to provide way for capture raw fingerprint materials. 

## Fingerprint template
### FT

Fingerprint template is a encrypted, non-reverse-able and non-associative instance of the fingerprint raw materials. When the fingerprint enrolled, a fingerprint template and fingerprint ID are created where [fingerprint ID](#fingerprint-id) is unique.

## Identification service

## Match on chip
### MOC

## Match on host
### MOH

## Micro Controller Unit
### MCU

## Management Engine
### ME

## Public key encryption

also called asymmetric encryption, 是一种利用不同密钥进行加密解密的方法，该方法涉及到一对密钥，一个称为公开密钥（Public Key，简称公钥），另一个称为私有密钥（Private Key，简称私钥），使用公钥加密的密文可使用私钥进行解密，反之亦然。公钥可以被所有人获知，然而私钥只有生成密钥的个人或机构知道。公私钥加密常被用于数字签名、数字证书、身份认证等领域。

加密金鑰可以公開。

*  可以達到不可否認性。

*  金鑰分配及管理方便。

– 公開金鑰系統的缺點：
*  就是加/解密的速度緩慢。以最常用的公開金鑰密碼系統之一的 RSA 與秘密金鑰密碼系統之一的 DES 相比較，二者的運作速度相差將近一千倍。 

Several approaches for public key encryption:
* Diffie and Hellman (DH) Public-key Cryptosystem
* RSA (Rivest, Shamir and Adleman’s Scheme) 

See more in [wiki](https://en.wikipedia.org/wiki/Public-key_cryptography)

## Secret key encryption
秘密金鑰密碼系統(Secret Key Cryptosystem): 知道加密金鑰 即知道解密金鑰 ，反之亦然。又稱為對稱金鑰密碼系統(Symmetric Key Cryptosystem)，或單一金鑰密碼系統(One-Key Cryptosystem)。 

Several approaches for secrete key encryption: 
* DES-CBC
* 3-DES [^1]
* RC5
* IDEA
* CAST-128
* Blowfish 

## Secure Element
### SE

A Secure Element (SE) is a tamper-resistant platform (typically a one chip secure [MCU](#mcu)) capable of securely hosting applications and their confidential and cryptographic data (e.g. key management) in accordance with the rules and security requirements set forth by a set of well-identified trusted authorities. The standardization of SE mainly comes from EMV and Globalplatform.

## Secure requirements

## Trusted Execution Environment
### TEE

可信执行环境（Trusted Execution Environment）是一个运行在智能终端中但独立于智能终端开放操作系统的隔离运行环境，能够提供应用隔离运行、可信应用及其资源的完整性和保密性保护等功能。其所能提供的安全功能包括不限于：通过安全的初始化过程，TEE能够保证运行在其中的应用代码是完整和可信的；提供与REE相隔离的TEE安全服务，如可信用户界面（TUI）等；能够提供TEE环境下的数据和密钥等的安全存储；能够提供可靠的随机数产生器、密码服务接口等。

根据不同的实现方式，TEE包括：ARM平台的基于Trustzone技术实现的TEE、Intel提出的基于SGX(Software Guard Extensions)沙箱技术实现的TEE等。

## Trust service

Trust service is an essential of the device security, providing digital signature to the result of the fingerprint matching. The trust service request to execute in trust environment to standalone to create secrete key and encryption/ decryption for digital signature. The trust environment might be [TEE](#TEE) or [SE](#SE).

## Trust service provider (TSP)

Service provider of [Trust service](#trust-service)

## Fingerprint unique ID

Fingerprint unique ID provides the uniqueness of the whole ecosystem. It is a combination of Device ID, Fingerprint ID, and User ID.

## U2F

i4R module support U2F with the behavior of providing the U2F Token with the fingerprint verified.

See more U2F related information in [wiki](https://en.wikipedia.org/wiki/Universal_2nd_Factor)

## User ID

This is the user account in the operating system. Different users will have different IDs in the same device.  The login user ID might be derived by operating system user account. Finger ID in different User ID might be duplicate and so that the uniqueness comes from only the User ID with finger ID together. That is the way how card ID and user account of whole system.

# References

## Footnotes

[^1]: DES 的明文與密文長度都是 64 bits，而金鑰長度是 56 bits。因此使用DES 加密時，必須將原文拆成每 8 bytes 一組，分別加密。但是由於DES 所使用的金鑰長度只有 56 bits，在目前硬體速度下已經不夠安全，因此有些人會使用 3-DES，將金鑰長度增加一倍