# Terms and definitions

## Application Processor
### AP

## Authentication

Authentication is a process in which the [credentials](#credentials) provided are compared to those on file in a database of authorized users’ information on a local operating system or within an authentication server. If the [credentials](#credentials) match, the process is completed and the user is granted authorization for access.

An authentication factor is a category of credential used for identity verification. The three most common categories are often described as **something you know** (the knowledge factor), **something you have** (the possession factor) and **something you are** (the inherence factor).

**Authentication factors**

* **something you know** -- a category of authentication [credentials](#credentials) consisting of information that the user possesses, such as a personal identification number (PIN), a user name, a password or the answer to a secret question.

* **something you have** -- a category of [credentials](#credentials) based on items that the user has with them, typically a hardware device such as a security token or a mobile phone used in conjunction with a software token.
* **something you are** -- a category of user authentication [credentials](#credentials) consisting of elements that are integral to the individual in question, in the form of biometric data.
User location and current time are sometimes considered the fourth factor and fifth factor for authentication. The ubiquity of smartphones can help ease the burdens of multifactor authentication for users.  Most smartphones are equipped with GPS, enabling reasonable surety confirmation of the login location. Lower surety measures include the MAC address of the login point or physical presence verifications through cards and other possession factor elements.

**User authentication vs. machine authentication**

User authentication occurs within most human-to-computer interactions other than guest accounts, automatically logged-in accounts and kiosk computer systems. Generally, a user has to enter or choose an ID and provide their password to begin using a system. User authentication authorizes human-to-machine interactions in operating systems and applications as well as both wired and wireless networks to enable access to networked and Internet-connected systems, applications and resources.

Machine authentication can be carried out with machine [credentials](#credentials) much like a users’ ID and password only submitted by the device in question. They can also use digital certificates issued and verified by a Certificate Authority (CA) as part of a public key infrastructure to prove identification while exchanging information over the Internet, like a type of digital password.


See more in [Authentication wiki](https://en.wikipedia.org/wiki/Authentication).

## Authenticator

Authenticator is a physical device providing [authentication](#authentication) functionality.

## Authenticator ID

An authenticator use the authenticator ID to ensure the physical device uniqueness and integrity.

```
i4R authentication module provides unique and integrity ID for the 
authenticator and device.

Authenticator ID comes from the fingerprint sensor UUID built in in 
sensor testing stage and the i4R module KeyCode built in to module 
in module testing stage.  

fingerprint sensor UUID- ensure unique
i4R KeyCode- ensure unique, integrity
```

## Authentication service

## CDF

CDF is short name of [Microsoft companion device framework](https://docs.microsoft.com/en-us/windows/uwp/security/companion-device-unlock). A framework provide approach for devices to unlock windows 10 machine.

```
i4R module support CDF token for unlock Windows 10 with the behavior of 
providing the CDF Token with the fingerprint verified.
```
## Certificates
### Digital certificates

In [cryptography](#cryptography), a public key certificate, also known as a digital certificate is an electronic document used to prove the ownership of a public key. The certificate includes 
* information about the key, 
* information about the identity of its owner (called the subject), 
* the digital signature of an entity that has verified the certificate's contents (called the issuer).

The format for public key certificates is defined by X.509. Because X.509 is very general, the format is further constrained by profiles defined for certain use cases, such as Public Key Infrastructure (X.509) as defined in RFC 5280.

Certificates are public documents you give to everyone, like business cards. They're a way to reliably link your identity information (your name and email address, or your web server's fully-qualified domain name) to your public key.

| Credentials vs. Certificates  | Private key | Public key |
| ----------------------------- | ----------- | ---------- |
| [Credentials](#credentials)   | Y           | Y          |
| [Certificates](#certificates) |             | Y          |

See more in [wiki](https://en.wikipedia.org/wiki/Public_key_certificate)

## Certificate Authority
### CA

Certificate Authority (CA) is the authority to issue and manage the digital certificates. 

## CPU Central Processing Unit
### CPU

## Credentials

Unlike plain [certificate](#Certificates), credentials (often packaged as PKCS#12 files: .p12, .pfx) also include the private key that forms a matched set with the public key in the certificate.


| Credentials vs. Certificates  | Private key | Public key |
| ----------------------------- | ----------- | ---------- |
| [Credentials](#credentials)   | Y           | Y          |
| [Certificates](#certificates) |             | Y          |

## Crypto
### Cryptography
### Cryptosystem

A complete Cryptosystem provide the 4 assurance.

* Secrecy: to avoid illegal receiver to get the information.

* Authenticity: Ensure the legal of the information sender, that is, ensure the information is sent by the sender, not fake, or re-send of old information.

* Integrity: Ensure the information is not modified intentionally or not
* Non-repudiation: After sent the information, the sender can't deny the send of the information.


## Device

Smart devices with internet connection and fingerprint authenticator like smart phones, notebooks, tablets or embedded devices.

## Device ID

 ID for the device, it, might comes from the MAC address network adapter or bluetooth.

```
In the practical design of i4R authentication module, the robust unique Device ID 
comes from the combination of smart device ID and Authenticator ID.
```
## Digital Signature

A method to ensure the truthiness and correctness of a information. A legal digital signature ensures the receivers with 3 information:

1. The [digital signature](#digital-signature)-ed information was created by the sender truly.
2. The sender can't deny the sending of the information to the receiver.
3. The information is not modified in the middle of transmission from the sender to the receiver.

## False Acceptance Rate
### FAR

The probability that the system incorrectly matches the input pattern to a non-matching template in the database. It measures the percent of invalid inputs that are incorrectly accepted.

From different application, FAR, FRR are required as below

| Biometric Performance Levels     | FRR      | FAR         |
| -------------------------------- | -------- | ----------- |
| FIDO biometric requirement       | FRR < 3% | FAR < 1:10K |
| Union bank biometric requirement | FRR < 3% | FAR < 1:50K |

## Fingerprint ID

The unique ID for the fingerprint in a device. Even remove and enroll the fingerprint will not have the same fignerprint ID. The fingerprint ID is the result of the process of fingerprint matching from the verifying fingerprint and stored fingerprint templates. If matched, then return the fingerprint template ID.

## False Rejection Rates
### FRR

The probability that the system fails to detect a match between the input pattern and a matching template in the database. It measures the percent of valid inputs that are incorrectly rejected.

## FIDO

FIDO is short name of The FIDO ("Fast IDentity Online") Alliance to address the lack of interoperability among [strong authentication](#strong-authentication) devices and the problems users face creating and remembering multiple user names and passwords. See more in [FIDO wiki](https://en.wikipedia.org/wiki/FIDO_Alliance). 

For FIDO, there are 3 protocols: UAF 1.1, U2F 1.1 and FIDO2. The features and comparison of the 3 protocols are as below.

| **Use Cases**                  | **UAF 1.1** | **U2F 1.1** | **FIDO2** |                                       **Comments**                                        |
| ------------------------------ | :---------: | :---------: | :-------: | :---------------------------------------------------------------------------------------: |
| First Factor                   |      Y      |             |     O     |                                                                                           |
| Second Factor                  |      Y      |      Y      |     O     |                                                                                           |
| Bound                          |      Y      |      Y      |     Y     |                                                                                           |
| Roaming                        |      Y      |      Y      |     Y     |                                                                                           |
| Transaction Display            |      Y      |             |     O     |                                                                                           |
| Biometrics                     |      Y      |      O      |     O     |                     FIDO 2.0 requires UVM extension for biometrics(?)                     |
| User Verification Index        |      O      |             |     O     | Reduces "friendly-fraud" by enforcing which biometric index (i.e. finger) will be allowed |
| Geolocation                    |             |             |     O     |                                                                                           |
| EMV UVC                        |             |             |     O     |                                                                                           |
| **Metadata**                   |             |             |           |                                                                                           |
| Metadata Support               |      O      |      O      |     O     |                                                                                           |
| MDS Support                    |      O      |      O      |     O     |                                                                                           |
| **Client APIs**                |             |             |           |                                                                                           |
| Android                        |      Y      |             |           |                                                                                           |
| iOS                            |      Y      |             |           |                                                                                           |
| Browser / JavaScript           |      D      |      D      |     D     |                                                                                           |
| "Generic" Syntax-Free Platform |             |             |     Y     |                                                                                           |
| **Authenticator Interfaces**   |             |             |           |                                                                                           |
| Android                        |      Y      |             |           |                                                                                           |
| iOS                            |      Y      |             |           |                                                                                           |
| Windows                        |      Y      |             |           |                                                                                           |
| APDU                           |             |      Y      |           |                                                                                           |
| CTAP                           |             |      Y      |     Y     |                                                                                           |
| **Transports**                 |             |             |           |                                                                                           |
| USB                            |             |      O      |     O     |                                                                                           |
| NFC                            |             |      O      |     O     |                                                                                           |
| BLE                            |             |      O      |     O     |                                                                                           |
| APDU                           |      Y      |             |           |                                                                                           |

| Legend |                                          |
| ------ | ---------------------------------------- |
| Y      | Supported                                |
| O      | Optionally Supported                     |
| D      | Supported, but Different Implementations |
|        | Not Supported                            |
    
## Fingerprint Service
## FPS

Fingerprint service includes 
* fingerprint image capture- image capturing from [FS](#fs) 
* fingerprint image pre-processing- including finger on/off detection, fingerprint noise improvement/ reduction, fake fingerprint detection 
* fingerprint matcher- fingerprint verification between captured image and [FT](#FT). 
* [fingerprint template](#fingerprint-template) storing- the same as [FT](#FT).

## Fingerprint sensor
### FS

Capacity, optical,or thermal fingerprint sensor to provide ways for capture raw fingerprint materials. 

## Fingerprint template
### FT

Fingerprint template is a encrypted, non-reverse-able and non-associative instance of the fingerprint raw materials. When a fingerprint enrolled, a fingerprint template and a unique [fingerprint ID](#fingerprint-id) are created.

## Flexible Printed Circuit Board
### FPCB

Small size Flex circuit. 

See more in [wiki](https://en.wikipedia.org/wiki/Flexible_electronics)

```
i4R FPCB module dimension as 39.6 mm x 15.0 mm provides flexible mechanical 
design for wearable, smart phone.  
```

## Identification service

## Match on chip
### MOC

Match on chip, MOC, or matcher on chip, that is embedded the matcher in the MCU or SE so that the matcher can standalone working on the chip. There are two type of MOC based on secure requirements: [SE Matcher](#se-matcher), [MCU Matcher](#mcu-matcher).


| MOC | Matcher     | Description    | Product                         |
| --- | ----------- | -------------- | ------------------------------- |
| MCU | MCU Matcher | Matcher in MCU | i4R with SE disabled            |
| SE  | SE Matcher  | Matcher in SE  | i4R with SE enabled, k4R module |


## Match on host
### MOH

Match on host, or matcher on host, that is embedded the matcher in the external host so that the raw fingerprint image is read and transfer to external host matcher. Two type of MOH based on secure requirements: [TEE Matcher](#tee-matcher), [REE Matcher](#ree-matcher).

| MOH | Matcher     | Description    | Product                                |
| --- | ----------- | -------------- | -------------------------------------- |
| REE | REE Matcher | Matcher in REE | ETU801, Egistec Android FP & SDK (REE) |
| TEE | TEE Matcher | Matcher in TEE | ETU803, Egistec Android FP & SDK (TEE) |

## Micro Controller Unit
### MCU

## MCU Matcher

## Management Engine
### ME

## Multi factor authentication
### MFA

See more in [Strong Authentication](#strong-authentication)

## Public key encryption

also called asymmetric encryption, a method to encrypt and decrypt with different paired key, one is public key, another is private key. The information encrypted with public key can be decrypted with private key. The public key can be public known and private key is private stored. Public key encryption is commonly used as digital signature, digital certificate, and  identification. 

The advantages of the public key is
* Easy public key distribution and management.
* Provide non-repudiation 
The disadvantages of the public key encryption is slow speed performance. Taking RSA and DES as an example, RSA and DES have one thousand times performance gap.

Several approaches for public key encryption:
* Diffie and Hellman (DH) Public-key Cryptosystem
* RSA (Rivest, Shamir and Adleman’s Scheme) 

See more in [wiki](https://en.wikipedia.org/wiki/Public-key_cryptography)

## REE Matcher

## Secret key encryption
The key for encryption is the same key for descryption. Also called as Symmetric Key Cryptosystem or One-Key Cryptosystem.

Several approaches for secrete key encryption: 
* DES-CBC
* 3-DES
* RC5
* IDEA
* CAST-128
* Blowfish 

## Secure Element
### SE

A Secure Element (SE) is a tamper-resistant platform (typically a one chip secure [MCU](#mcu)) capable of securely hosting applications and their confidential and cryptographic data (e.g. key management) in accordance with the rules and security requirements set forth by a set of well-identified trusted authorities. The standardization of SE mainly comes from EMV and Globalplatform.

## SE Matcher

## Secure requirements

## Strong Authentication

Strong authentication is often used to refer to two factor authentication (2FA) or multifactor authentication (MFA). That usage probably came about because MFA is a widely-applied approach to strengthen authentication. In cryptography, strong authentication is defined as a system involving multiple challenge/ response answers. Because such a system involves multiple instances from a single factor (the knowledge factor), it is an example of single-factor authentication (SFA), regardless of its strength.

Although strong authentication is not necessarily multifactor, multifactor authentication processes have become commonplace for system logins and transactions within systems with high security requirements.

Two factor (2FA) and three factor authentication (3FA) are becoming common; four factor (4FA) and even five factor (5FA) authentication systems are used in some high-security installations. The use of multiple factors increases security due to the unlikelihood that an attacker could access all of the elements required for authentication. Each additional factor increases the security of the system and decreases the likelihood that it could be breached.

## Trusted Execution Environment
### TEE

Trusted Execution Environment is a isolated execution environment in smart device operating system providing
* Isolated execution
* Trusted integrity
* Secure protection

The secure functions of TEE include but not only: 
* Secure boot
* Trusted, integrity, secure application execution 
* Isolated from REE
* Trusted UI
* Secure storage for private key
* True random number generator
* Encryption/ decryption service interface

With different implementation, TEE includes: Trust-zone TEE in ARM platform, SGX (Software Guide Extensions) TEE.

## TEE Matcher

## Trust service

Trust service is an essential of the device security, providing digital signature to the result of the fingerprint matching. The trust service request to execute in trust environment to standalone to create secrete key and encryption/ decryption for digital signature. The trust environment might be [TEE](#TEE) or [SE](#SE).

## Trust service provider (TSP)

Service provider of [Trust service](#trust-service)

## Fingerprint unique ID

Fingerprint unique ID provides the uniqueness ID of the whole ecosystem. It is a combination of Device ID, Fingerprint ID, and User ID.

## U2F

i4R module support U2F with the behavior of providing the U2F Token with the fingerprint verified.

See more U2F related information in [wiki](https://en.wikipedia.org/wiki/Universal_2nd_Factor)

## User ID

This is the user account in the operating system. Different users will have different IDs in the same device.  The login user ID might be derived by operating system user account. [Fingerprint ID](#fingerprint-id) in different User ID might be duplicate and so that the uniqueness comes from only the User ID with [fingerprint ID](#fingerprint-id) together. 

That is the uniqueness ID of the whole ecosystem will depend the combination of [Device ID](#device-id), [Authenticator ID](#authenticator-id), [fingerprint ID](#fingerprint-id), and User ID.