# Chapter 29 — TLS 1.3 and Internet Routing Security

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Describe the inputs and outputs of authenticated encryption (AEAD) and explain why it is safer than attaching a MAC and then encrypting
> 2. Describe the message flow and key share of the TLS 1.3 handshake and calculate when the first response arrives for a given number of round trips
> 3. Explain what forward secrecy means and why TLS 1.3 removed RSA key transport
> 4. Recompute the root of a Certificate Transparency log's Merkle tree from an inclusion proof
> 5. Explain how prefix hijacking attracts traffic through longest prefix matching
> 6. Give the three route origin validation outcomes from ROAs and explain their limits and the parts that BGPsec and ASPA address

---

## Table of Contents

- [1. The Structure up to TLS 1.2 and Its Limits](#1-the-structure-up-to-tls-12-and-its-limits)
  - [1.1 Known Attacks and Their Causes](#11-known-attacks-and-their-causes)
  - [1.2 Forward Secrecy](#12-forward-secrecy)
- [2. Authenticated Encryption (AEAD)](#2-authenticated-encryption-aead)
  - [2.1 Inputs and Outputs of AEAD](#21-inputs-and-outputs-of-aead)
  - [2.2 Comparison with MAC-then-Encrypt](#22-comparison-with-mac-then-encrypt)
  - [2.3 AES-GCM and ChaCha20-Poly1305](#23-aes-gcm-and-chacha20-poly1305)
  - [2.4 No Nonce Reuse](#24-no-nonce-reuse)
- [3. The TLS 1.3 Handshake](#3-the-tls-13-handshake)
  - [3.1 Message Flow](#31-message-flow)
  - [3.2 Round Trips and HelloRetryRequest](#32-round-trips-and-helloretryrequest)
  - [3.3 Key Schedule](#33-key-schedule)
  - [3.4 Backward Compatibility and Downgrade Protection](#34-backward-compatibility-and-downgrade-protection)
  - [3.5 Resumption and Hybrid Key Agreement](#35-resumption-and-hybrid-key-agreement)
- [4. Certificates and Certificate Transparency](#4-certificates-and-certificate-transparency)
  - [4.1 Validating a Certificate Chain](#41-validating-a-certificate-chain)
  - [4.2 Public Logs and SCTs](#42-public-logs-and-scts)
  - [4.3 Merkle Trees and Inclusion Proofs](#43-merkle-trees-and-inclusion-proofs)
- [5. The Trust Problem of BGP and Prefix Hijacking](#5-the-trust-problem-of-bgp-and-prefix-hijacking)
  - [5.1 Route Advertisements without Verification](#51-route-advertisements-without-verification)
  - [5.2 The Same Prefix and a More Specific Prefix](#52-the-same-prefix-and-a-more-specific-prefix)
  - [5.3 The 2008 YouTube Hijack](#53-the-2008-youtube-hijack)
  - [5.4 Operational Countermeasure: Filtering](#54-operational-countermeasure-filtering)
- [6. RPKI and Route Origin Validation](#6-rpki-and-route-origin-validation)
  - [6.1 Structure of the RPKI](#61-structure-of-the-rpki)
  - [6.2 Route Origin Validation (ROV)](#62-route-origin-validation-rov)
  - [6.3 Maximum Length and Forged Origins](#63-maximum-length-and-forged-origins)
  - [6.4 Path Validation: BGPsec and ASPA](#64-path-validation-bgpsec-and-aspa)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. The Structure up to TLS 1.2 and Its Limits

The TLS of Chapter 26, Section 6 had the client encrypt the pre-master secret (PMS) with the server's public key and send it, and it attached a MAC to each record and then encrypted the record together with the MAC. This structure carried over from SSL to TLS 1.2. TLS 1.3, standardized as RFC 8446 in August 2018, redesigned much of it [1]. RFC 9846, published in July 2026, is a minor revision that keeps the same version number and stays backward compatible, and it replaces RFC 8446 [2]. This chapter describes TLS 1.3 as RFC 9846 specifies it.

### 1.1 Known Attacks and Their Causes

To understand the design of TLS 1.3, it helps to look first at the attacks the earlier versions suffered. RFC 7457 summarizes the known attacks on TLS and DTLS [3]. Table 1 collects those that relate directly to the structure of Chapter 26.

| Attack | Cause | Response in TLS 1.3 |
|:-----|:-----|:-----|
| Padding oracle (Lucky Thirteen, POODLE) | In a structure that computes a MAC and then encrypts with CBC, differences in how the receiver checks the padding and the MAC show up in processing time or errors, and the attacker decrypts ciphertext | Removes the cipher suites that use CBC and keeps only AEAD |
| RC4 attacks | Biases in the RC4 keystream recover the same plaintext encrypted many times | Removes RC4 |
| CRIME | With compression at the TLS layer, an active attacker learns cookies inside the ciphertext | Removes compression |
| Renegotiation attack | The attacker first opens a TLS session with the server and sends data, then splices the client's handshake onto that session as a renegotiation, putting its own data in front of the client's request | Removes renegotiation |

*Table 1. Attacks known up to TLS 1.2 and the response in TLS 1.3*

RFC 7457 states that padding oracle attacks are a consequence of the design that computes the MAC first and then encrypts (MAC-then-encrypt) [3]. The record of Chapter 26, Section 6.2 used exactly this order. The receiver must first decrypt and strip the padding added to fill the CBC blocks before it can check the MAC. If its reaction to bad padding differs even slightly from its reaction to a bad MAC, the attacker sends manipulated ciphertexts many times and learns the plaintext one byte at a time from the difference. The renegotiation attack is the one RFC 5746 fixed: the server treats the client's handshake as a renegotiation of the session the attacker opened and takes the data the attacker sent first as coming from the client [4]. RFC 7465 prohibited RC4 in TLS in 2015 [5], and RFC 8996 deprecated TLS 1.0 and 1.1 in 2021 [6].

TLS 1.3 chose to remove such features instead of patching them. RFC 9846 lists the following as major differences from TLS 1.2 [2].

- The remaining symmetric encryption algorithms are all AEAD.
- Cipher suites with static RSA and static Diffie-Hellman key exchange were removed.
- All handshake messages after the ServerHello are encrypted.
- The key derivation function was redesigned on the basis of HKDF.
- Superfluous messages such as ChangeCipherSpec were removed (kept only when needed for compatibility with middleboxes).
- Compression, DSA signatures, and custom DHE groups were removed.

A connection that has negotiated TLS 1.3 also cannot renegotiate [2].

### 1.2 Forward Secrecy

Another weakness, not in Table 1, appears when a long-term private key leaks later.

> **Definition:** **Forward secrecy** is the property that, even if a long-term secret key (such as the private key of the server certificate) leaks later, the session keys and data of sessions that ended before then are not revealed.

In the handshake of Chapter 26, Section 6.3, the client encrypts the PMS with the server's public key and sends it. Suppose Trudy records every record of a session in 2025 and steals the server's private key in 2026. Trudy takes the encrypted PMS out of the recorded handshake, decrypts it with the private key, and, with the two nonces that crossed in plaintext, computes the master secret and the four session keys. Trudy can then decrypt all the recorded application data. A single private key becomes the key that opens every past session made with it. RSA transport of the PMS thus has no forward secrecy.

The situation changes if Diffie-Hellman key agreement (Chapter 26, Section 2.9) is done with values chosen fresh for each connection and those values are erased when the handshake ends. The session key is computed from secret values x and y that the two parties used only in that connection, and only g^x mod p and g^y mod p cross the network. Stealing the server's private key later does not let anyone recompute the session key, because x and y were already erased. The server's private key is used only for the signature that shows the server is genuine. RFC 9846 states that keys obtained from (EC)DHE key agreement with fresh asymmetric keys for each connection are forward secret [2].

> **Caution:** Forward secrecy protects only past sessions. RFC 9846 states that TLS does not provide post-compromise security [2]. An attacker who stole the private key can impersonate the server in connections made afterwards, so as soon as a leak is known the certificate must be revoked and replaced with a new key.

> **Key Point:** Instead of blocking attacks one by one, TLS 1.3 removed the features that caused them. CBC and RC4 gave way to AEAD, RSA key transport gave way to one-time (EC)DHE key agreement, and compression and renegotiation disappeared.

---

<br>

## 2. Authenticated Encryption (AEAD)

### 2.1 Inputs and Outputs of AEAD

Chapter 26 taught the block cipher and CBC for confidentiality (Chapter 26, Sections 2.4 and 2.5) and the MAC for integrity (Chapter 26, Section 3.3) separately, then joined the two in the TLS record. Authenticated encryption bundles the two functions into one algorithm.

> **Definition:** **AEAD**, short for authenticated encryption with associated data, is a symmetric key encryption scheme that encrypts the plaintext and also detects forgery or modification of associated data that travels with the plaintext without being encrypted.

RFC 5116 defines AEAD as an interface of two operations [7].

- **Authenticated encryption:** Takes a key K, a nonce N, a plaintext P, and associated data A, and returns a ciphertext C. C contains both the encrypted plaintext and an **authentication tag** that checks integrity.
- **Authenticated decryption:** Takes K, N, C, and A, and returns the plaintext P if the inputs are authentic, or the special value FAIL, which signals failure, if any of them was modified.

The associated data A is not encrypted but enters the tag computation, so if an attacker changes A, decryption fails. Information that the receiver must read in plaintext but that must not change, such as a header, goes into A. TLS 1.3 uses the record header (type, version, length) as associated data [2]. The first three fields that the record of Chapter 26, Section 6.2 left unencrypted are now protected by the tag.

### 2.2 Comparison with MAC-then-Encrypt

In AEAD the receiver checks the tag first and releases the plaintext only if the tag is correct. If the tag is wrong it returns only FAIL and exposes neither the decrypted plaintext nor the state of the padding. The padding oracle attacks of Section 1.1 exploited differences arising while the receiver decrypted a modified ciphertext and checked its padding, so they do not work in this order. RFC 7457 also names authenticated encryption such as AES-GCM as a countermeasure to Lucky Thirteen [3].

| Aspect | TLS record of Chapter 26 | TLS 1.3 record |
|:-----|:-----|:-----|
| Algorithms | Chooses a block cipher (CBC) and a MAC separately | Chooses a single AEAD algorithm |
| Order of processing | Computes the MAC, then encrypts the data and the MAC together | Produces the ciphertext and tag at once from the plaintext and associated data |
| Header protection | The first three fields lie outside the MAC | The record header enters the tag as associated data |
| Receiver's check | Decrypts, strips the padding, then checks the MAC | Releases the plaintext only after checking the tag |

*Table 2. Record protection in the TLS of Chapter 26 and in TLS 1.3*

### 2.3 AES-GCM and ChaCha20-Poly1305

TLS 1.3 defines five cipher suites [2]. A cipher suite fixes the pair of an AEAD algorithm and the hash algorithm used with HKDF (Section 3.3). Unlike the handshake of Chapter 26, Section 6.3, which chose a symmetric cipher, a public key algorithm, and a MAC all at once, the key exchange method and the signature algorithm are negotiated separately from the cipher suite.

| Cipher suite | AEAD | Hash for HKDF |
|:-----|:-----|:-----|
| TLS_AES_128_GCM_SHA256 | AES-128-GCM | SHA-256 |
| TLS_AES_256_GCM_SHA384 | AES-256-GCM | SHA-384 |
| TLS_CHACHA20_POLY1305_SHA256 | ChaCha20-Poly1305 | SHA-256 |
| TLS_AES_128_CCM_SHA256 | AES-128-CCM | SHA-256 |
| TLS_AES_128_CCM_8_SHA256 | AES-128-CCM (8-byte tag) | SHA-256 |

*Table 3. Cipher suites of TLS 1.3*

AES-GCM uses the AES of Chapter 26, Section 2.4 in an authenticated encryption mode called GCM, and ChaCha20-Poly1305 combines the stream cipher ChaCha20 with Poly1305, a high-speed MAC. RFC 8439 explains that ChaCha20 is about three times faster than AES in software-only implementations on platforms without AES hardware and is designed to resist timing attacks that exploit cache collisions [8]. ChaCha20-Poly1305 is therefore the better choice on devices without AES hardware.

| Algorithm | Key length | Nonce length | Tag length |
|:-----|:-----|:-----|:-----|
| AEAD_AES_128_GCM | 16 bytes | 12 bytes | 16 bytes |
| AEAD_CHACHA20_POLY1305 | 32 bytes | 12 bytes | 16 bytes |

*Table 4. Parameters of two AEAD algorithms*

The values in Table 4 are those defined in RFC 5116 and RFC 8439 [7], [8].

### 2.4 No Nonce Reuse

RFC 5116 requires a distinct nonce for every authenticated encryption under the same key [7]. In GCM, encrypting twice with the same key and the same nonce destroys the confidentiality of the two plaintexts and even exposes the internal key used for integrity, which makes later forgeries easy [7]. How nonces are produced is therefore an important design element of any protocol that uses AEAD. It is the same problem as in Chapter 26, Section 2.5, where a protocol using CBC had to define how to distribute the IV.

TLS 1.3 does not send a nonce with each record; both sides compute it [2]. The handshake derives, for each direction, a 12-byte value write_iv along with the write key, and for each record the 64-bit sequence number is padded on the left with zeros to 12 bytes and XORed with write_iv to form the nonce. The sequence number starts at 0 and grows by 1 per record, so the same nonce never appears twice under one key. Just as Chapter 26, Section 6.2 put the sequence number into the MAC computation to stop replayed and reordered records, here the sequence number goes into the nonce. If Trudy reorders records, the receiver forms the nonce from a different sequence number when decrypting, so the tag check fails.

**Example.** Find the nonces of the records with sequence numbers 0, 1, and 258 when write_iv is 5a f1 2c 07 9e 33 d4 80 1b 6e c2 49 in hexadecimal. Since 258 = 0x0102, padding it to 12 bytes gives 00 00 00 00 00 00 00 00 00 00 01 02. The XOR affects only the last two bytes.

```python
iv = bytes.fromhex("5af12c079e33d4801b6ec249")

def nonce(seq):
    s = seq.to_bytes(len(iv), "big")
    return bytes(a ^ b for a, b in zip(iv, s))

for seq in (0, 1, 258):
    print(seq, nonce(seq).hex(" "))
```

`nonce` turns the sequence number into a 12-byte big-endian integer, the same length as write_iv, and XORs the two byte strings byte by byte. The output is as follows.

```text
0 5a f1 2c 07 9e 33 d4 80 1b 6e c2 49
1 5a f1 2c 07 9e 33 d4 80 1b 6e c2 48
258 5a f1 2c 07 9e 33 d4 80 1b 6e c3 4b
```

For sequence number 1 the last byte becomes 49 XOR 01 = 48, and for 258 the bytes become c2 XOR 01 = c3 and 49 XOR 02 = 4b.

> **Key Point:** AEAD provides confidentiality and integrity in one operation and releases the plaintext only after checking the tag. In exchange, a nonce must never be used twice with the same key, so TLS 1.3 forms a different nonce for each record by XORing the sequence number with write_iv.

---

<br>

## 3. The TLS 1.3 Handshake

### 3.1 Message Flow

RFC 9846 divides the handshake into three phases [2]. The **key exchange** phase establishes shared keying material and selects the cryptographic parameters. Everything after this phase is encrypted. The **server parameters** phase establishes the remaining parameters, such as whether the client is authenticated. The **authentication** phase authenticates the server (and, if needed, the client), confirms the keys, and confirms that the handshake was not tampered with.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (key_share, supported_versions)
    Note over S: computes the shared secret, derives handshake keys
    S->>C: ServerHello (key_share)
    S->>C: {EncryptedExtensions}
    S->>C: {Certificate}
    S->>C: {CertificateVerify}
    S->>C: {Finished}
    Note over C: computes keys, checks the signature and Finished
    C->>S: {Finished}
    C->>S: [Application Data]
    S->>C: [Application Data]
```

*Figure 1. Full TLS 1.3 handshake*

In Figure 1, messages in braces `{}` are protected with keys derived from the handshake traffic secret, and messages in brackets `[]` with keys derived from the application traffic secret [2]. Each message does the following.

1. **ClientHello:** Sends a random value that plays the role of the client nonce, the supported cipher suites, the list of supported versions (the supported_versions extension), and the accepted signature algorithms, together with a **key share (key_share)**. A key share is a one-time Diffie-Hellman public value made in a group the client chose (for example the X25519 elliptic curve). The client may send several key shares, one for each group it supports [2].
2. **ServerHello:** Sends the server random, the chosen cipher suite, and the server's key share made in the same group as one of the client's. Both parties can now compute the shared secret, which corresponds to g^xy in Chapter 26, Section 2.9.
3. **EncryptedExtensions:** Sends the remaining extensions that are not needed to set up the cryptographic parameters. It is the first message encrypted under the server handshake traffic secret [2].
4. **Certificate:** The server's certificate chain. Unlike in TLS 1.2 and earlier it travels encrypted, so an eavesdropper cannot see which certificate the client received.
5. **CertificateVerify:** The server's signature over the hash of all handshake messages exchanged so far. It is explicit proof that the server holds the private key that corresponds to the public key in the certificate [2].
6. **Finished:** A MAC over the hash of all handshake messages, which authenticates the handshake and the computed keys [2]. It plays the same role as steps 5 and 6 of Chapter 26, Section 6.3. The client sends its own Finished in the same way.

In Chapter 26, Section 6.3 the server's public key was used to encrypt the PMS, so the server's ability to decrypt that PMS was itself the server's authentication. In TLS 1.3 the session key is set by Diffie-Hellman key agreement, and the signature in CertificateVerify handles the server's authentication separately. Separating key agreement from authentication is what gives the forward secrecy of Section 1.2.

> **Definition:** The **transcript** is the concatenation, in order, of the messages exchanged in the handshake up to a given point; TLS 1.3 uses its hash as an input to signatures, MACs, and key derivation.

### 3.2 Round Trips and HelloRetryRequest

Because the client sends its key share in advance in the first message, the server can compute the shared secret from the ClientHello alone and send back everything up to the certificate and Finished at once. The full TLS 1.3 handshake therefore finishes in one round trip. How much this shortens the time to the first response when TCP, TLS, and HTTP are stacked was calculated in Chapter 27, Sections 1.1 and 3.2.

What happens if every key share the client sent is in a group the server does not accept? If the server finds an acceptable set of parameters but the ClientHello does not contain enough information, it sends a **HelloRetryRequest** naming the group to use, and the client sends the ClientHello again with a key share in that group [2]. One round trip is added, and the first ClientHello and the HelloRetryRequest remain in the transcript [2].

**Example.** With an RTT of 80 ms and ignoring processing and transmission times, find when the first response starts to arrive when an HTTP request is sent with TLS 1.3 over a new TCP connection, (a) when the key share matches and (b) when a HelloRetryRequest is needed. The third segment of the TCP handshake is sent together with the ClientHello.

| Time | (a) What the client receives | (b) What the client receives |
|:-----|:-----|:-----|
| 0 ms | Nothing (sends TCP SYN) | Nothing (sends TCP SYN) |
| 80 ms | TCP SYN + ACK (sends ClientHello) | TCP SYN + ACK (sends ClientHello) |
| 160 ms | ServerHello through Finished (sends Finished and the HTTP request) | HelloRetryRequest (sends a new ClientHello) |
| 240 ms | Start of the HTTP response | ServerHello through Finished (sends Finished and the HTTP request) |
| 320 ms | | Start of the HTTP response |

*Table 5. Timelines with and without a HelloRetryRequest (RTT = 80 ms)*

(a) takes 3 RTT = 240 ms and (b) takes 4 RTT = 320 ms. Since (b) equals the value for the TLS of Chapter 26 (the 4 RTT of Chapter 27, Section 1.1), clients put the key share of the group the server is most likely to support into the first message.

### 3.3 Key Schedule

Chapter 26, Section 6.2 showed how keys could be made by simply cutting the master secret into four pieces. TLS 1.3 builds its secrets step by step with a key derivation function called HKDF.

> **Definition:** **HKDF (HMAC-based Extract-and-Expand Key Derivation Function)** is a key derivation function made of an extract step, which concentrates the entropy of the input keying material into a fixed-length pseudorandom key, and an expand step, which stretches that key into output keys of the needed length and number.

RFC 5869 defines the two steps as follows [9]. Here HMAC-Hash is the HMAC of Chapter 26, Section 3.3, salt is a public value fed to the extract step, IKM is the input keying material, info is a string that distinguishes uses, L is the needed output length in bytes, and HashLen is the length of the hash output.

```text
HKDF-Extract(salt, IKM) -> PRK
    PRK = HMAC-Hash(salt, IKM)

HKDF-Expand(PRK, info, L) -> OKM
    N = ceil(L / HashLen)
    T(0) = empty string
    T(n) = HMAC-Hash(PRK, T(n-1) | info | n)
    OKM = first L octets of T(1) | T(2) | ... | T(N)
```

The key schedule of TLS 1.3 chains this extraction three times [2].

```mermaid
graph TB
    PSK["PSK (0 if none)"] --> ES["Early Secret"]
    ES --> D1["Derive-Secret(., derived)"]
    D1 --> HS["Handshake Secret"]
    DHE["(EC)DHE shared secret"] --> HS
    HS --> HTS["Handshake traffic secrets<br/>(client, server)"]
    HS --> D2["Derive-Secret(., derived)"]
    D2 --> MS["Main Secret"]
    Z["0"] --> MS
    MS --> ATS["Application traffic secrets<br/>(client, server)"]
    MS --> RS["Resumption secret"]
```

*Figure 2. Overview of the TLS 1.3 key schedule*

1. **Early Secret:** Extracted with a pre-shared key (PSK) received in an earlier connection as the IKM. If there is no PSK, 0 is used.
2. **Handshake Secret:** Extracted with a value derived from the Early Secret as the salt and the (EC)DHE shared secret as the IKM. From it, together with the transcript from ClientHello through ServerHello, the client and server handshake traffic secrets are made, which protect the `{}` messages of Figure 1.
3. **Main Secret:** Extracted with a value derived from the Handshake Secret as the salt and 0 as the IKM. From it, together with the transcript through the server's Finished, the application traffic secrets are made, and the resumption secret for the next connection is also made here.

From each traffic secret, HKDF-Expand again yields that direction's write key and write_iv (Section 2.4). Each key takes a different label and transcript, so keys for different directions or different stages are independent of one another. This implements the principle of Chapter 26, Section 6.2 that it is safer for Bob and Alice to use different keys in each direction. RFC 8446 called the third secret the Master Secret, and RFC 9846 calls it the Main Secret [1], [2].

### 3.4 Backward Compatibility and Downgrade Protection

TLS 1.3 keeps the outward form of the messages of TLS 1.2 and earlier. The version field of the ClientHello carries the TLS 1.2 value unchanged, the versions actually supported are announced in the supported_versions extension, and the list of compression methods contains a single 0, meaning no compression [2]. The ChangeCipherSpec protocol of Chapter 26, Section 6.5 has no meaning in TLS 1.3, but either side may send a meaningless ChangeCipherSpec record. This makes the handshake look like a TLS 1.2 session resumption and improves the chance that connections through middleboxes succeed; the receiver ignores the record [2]. It works around the same problem as the ossification of Chapter 27, Section 1.3 by keeping up appearances.

Keeping up appearances leaves room for a downgrade attack, in which the attacker makes the parties lower the version. In Chapter 26, Section 6.3 the MACs of steps 5 and 6 caught tampering with the algorithm list, but if the attacker lowers the version negotiation itself to TLS 1.2, the weak features of TLS 1.2 may come into use. So when a server that supports TLS 1.3 negotiates TLS 1.2, it fills the last 8 bytes of the server random with 44 4F 57 4E 47 52 44 01 (the ASCII of "DOWNGRD" followed by 01), and when it negotiates TLS 1.1 or below it sets the last byte to 00 [2]. A TLS 1.3 client that sees these values aborts the handshake. The ServerKeyExchange message of TLS 1.2 and below carries the server's signature over both random values, so as long as one-time key exchange is used the attacker cannot change the randoms without detection. Static RSA key exchange, however, gets no such protection [2].

### 3.5 Resumption and Hybrid Key Agreement

After the handshake the server can give the client the identity of a PSK derived from the resumption secret. In the next connection, if the client presents this PSK and the server accepts it, the full handshake, including certificate validation, is skipped [2]. Using the PSK together with (EC)DHE keeps forward secrecy, but using the PSK alone gives up forward secrecy [2]. 0-RTT, which carries application data in the first flight using a PSK, and its replay risk were covered in Chapter 27, Section 3.2. RFC 9846 also states that 0-RTT data has no forward secrecy by default and no protection against replay across connections [2].

The group of the key share is also the place where new algorithms come in. In August 2024 NIST standardized ML-KEM, a key encapsulation mechanism believed to be secure even against attackers with quantum computers, as FIPS 203 [10]. RFC 10024, published in August 2026, defines three hybrid key agreement mechanisms that combine ML-KEM with ECDHE as TLS 1.3 groups, and one of them, X25519MLKEM768, combines X25519 ECDH with ML-KEM-768 [11]. The client's key share carries the ML-KEM-768 encapsulation key and the X25519 public value concatenated [11]. A hybrid scheme, which combines both results into the key, stays secure as long as at least one of its components remains secure [11]. Only a group was added; the message flow of Figure 1 and the key schedule of Figure 2 stay the same.

---

<br>

## 4. Certificates and Certificate Transparency

### 4.1 Validating a Certificate Chain

In Chapter 26, Section 3.5 a certification authority (CA) verified an entity's identity and issued a certificate signing that entity's public key. On the real web, the browser or operating system holds in advance a list of public keys of trusted root CAs, and the server sends, in the Certificate message of Figure 1, its own certificate together with the certificate of the intermediate CA that signed it. The client checks the signature on the server certificate with the intermediate CA's public key and the signature on the intermediate CA's certificate with the root CA's public key, linking a chain of signatures up to a trusted root. It also checks that the certificate has not expired and that the name in the certificate matches the domain name it is connecting to. Only after all these checks does it use that public key to verify the signature in CertificateVerify.

The weakness of this structure lies in the scope of trust. Any CA the browser trusts can issue a certificate for any domain. If one CA is deceived or broken into and misissues a certificate for someone else's domain, that certificate passes every chain check. The owner of the domain may not even know such a certificate exists.

### 4.2 Public Logs and SCTs

**Certificate Transparency (CT)** reduces the problem of misissued certificates by having issued TLS server certificates recorded in public logs that anyone can read [12], [13]. The logs do not prevent misissuance, but they let anyone audit the activity of CAs and spot suspicious certificates [13]. The first specification, RFC 6962, appeared in June 2013, and version 2.0, RFC 9162, which replaces it, appeared in December 2021; both are RFCs with Experimental status [12], [13].

> **Definition:** A **CT log** is a public record to which certificates can only be appended and never deleted or changed (append-only), kept as a Merkle tree so that anyone can check this property.

> **Definition:** An **SCT (Signed Certificate Timestamp)** is a signed promise that a log returns, stating that it will append a submitted certificate to its Merkle tree within a fixed maximum merge delay.

The parties in CT are as follows.

- **CA:** Submits a certificate to logs before or after issuing it and receives SCTs.
- **TLS server:** Delivers the SCTs to the client in the handshake along with the certificate. An SCT can be delivered in three ways: as an extension inside the certificate, as a TLS extension, or in an OCSP response [12].
- **TLS client:** Checks the SCTs received with the certificate. RFC 6962 states the goal that clients refuse certificates that do not appear in a log [12].
- **Monitor:** Keeps reading the logs and watches for certificates issued for the domains it manages [12].
- **Auditor:** Uses the proofs of Section 4.3 to check that a log behaves as promised, that is, that certificates given SCTs actually entered the tree and that the tree was only appended to.

In practice, Chrome requires every publicly trusted TLS certificate to satisfy its CT policy in CT-enforcing versions [14]. When SCTs are embedded in the certificate, a certificate valid for 180 days or less needs SCTs from two distinct logs and one valid for more than 180 days from three, and two of them must come from logs of different operators [14]. A certificate that does not satisfy the policy fails validation [14]. To use a misissued certificate, one must put it in a public log, and the moment it is logged a monitor can catch it.

### 4.3 Merkle Trees and Inclusion Proofs

To check that a log is honest, one must be able to confirm that a particular certificate is in the log without downloading the whole log. CT solves this by building the log as a Merkle tree.

> **[Data Structures]** A Merkle tree is a binary tree that stores hashes of the data at the leaves and, at each internal node, the hash of its two children's hashes concatenated. A nearly balanced binary tree with n leaves has height ⌈log₂ n⌉.

RFC 9162 defines the leaf hash and the internal node hash as follows [13]. The prefixes 0x00 and 0x01 distinguish leaves from internal nodes and stop attacks that pass off an internal node's value as a leaf [13].

```text
leaf hash  = HASH(0x00 || entry)
node hash  = HASH(0x01 || left || right)
```

An **inclusion proof** is the list of sibling nodes needed to recompute the hashes from an entry's leaf up to the root [13]. The verifier checks that the computed value equals the root hash the log has signed and published. Consider the inclusion proof of the third entry, cert-C, in a log with four entries.

```mermaid
graph TB
    R["root = H(01, N01, N23)"] --> N01["N01 (proof value 2)"]
    R --> N23["N23 = H(01, L2, L3)"]
    N01 --> L0["L0 = H(00, cert-A)"]
    N01 --> L1["L1 = H(00, cert-B)"]
    N23 --> L2["L2 = H(00, cert-C)"]
    N23 --> L3["L3 (proof value 1)"]
```

*Figure 3. A Merkle tree with four entries and the inclusion proof of cert-C*

The inclusion proof of cert-C is [L3, N01]. The verifier computes L2 from cert-C, computes N23 with L2 on the left and L3 on the right, and computes the root with N01 on the left and N23 on the right. The following code runs this process with SHA-256.

```python
import hashlib

def H(b):
    return hashlib.sha256(b).digest()

def leaf(d):
    return H(b"\x00" + d)

def node(left, right):
    return H(b"\x01" + left + right)

entries = [b"cert-A", b"cert-B", b"cert-C", b"cert-D"]
l = [leaf(d) for d in entries]
n01 = node(l[0], l[1])
n23 = node(l[2], l[3])
root = node(n01, n23)
print("root ", root.hex()[:16])

# inclusion proof for entry 2 (cert-C): [l[3], n01]
proof = [l[3], n01]
h = leaf(b"cert-C")
h = node(h, proof[0])   # cert-C is a left child
h = node(proof[1], h)   # its parent is a right child
print("check", h.hex()[:16], h == root)

forged = node(proof[1], node(leaf(b"cert-X"), proof[0]))
print("forged", forged == root)
```

`leaf` and `node` transcribe the two definitions above. On the log's side the root is built from the four leaves; on the verifier's side the root is recomputed from cert-C and the two values of the proof alone. The last lines try the same proof with cert-X, which is not in the log. The output is as follows (only the first 16 hex digits of each hash are shown).

```text
root  3cb38be207ea3d72
check 3cb38be207ea3d72 True
forged False
```

The length of the proof equals the height of the tree, so with n entries it is about ⌈log₂ n⌉ hashes. Even for a log with a million entries, 20 hashes suffice. If a log gave a certificate an SCT but did not put it into the tree, it cannot produce an inclusion proof for that certificate, and an auditor catches it.

Whether a log only appended is checked with a **consistency proof**. Given the root of a tree of size m received earlier and the root of the current tree of size n, the log produces a list of nodes showing that the first m entries are unchanged and that entries were only added after them. RFC 9162 states that this list has at most ⌈log₂ n⌉ + 1 nodes [13]. If a log secretly deletes or alters past entries, it cannot produce a proof linking the earlier root to the current one.

> **Key Point:** CT does not prevent the misissuance of certificates but makes it impossible to hide. Because the log is a Merkle tree, inclusion and consistency proofs take only a few dozen hashes, and anyone can check the log's honesty.

---

<br>

## 5. The Trust Problem of BGP and Prefix Hijacking

### 5.1 Route Advertisements without Verification

In Chapter 15, Section 5.2, AS3 announced with the BGP message "AS3 x" that prefix x was inside it, and the announcement spread to AS2 and AS1. Nothing in this process checks whether AS3 really owns x or whether the announcement really passed through the ASes listed in the AS-PATH. The textbook of UC Berkeley's CS168 also explains that BGP has no built-in security guarantees and that a malicious AS can advertise a route to a destination it cannot reach [15].

> **Definition:** **Prefix hijacking** is an attack or accident in which an AS announces over BGP an address prefix it has no authority over and draws some or all of the traffic for that prefix to itself.

A hijack may be a deliberate attack or a configuration mistake. The captured traffic is dropped (a black hole), observed, or answered by a fake server. If the attacker does not hold a valid certificate for the domain, an HTTPS connection fails the certificate validation of Section 4.1, but the denial of service in which the connection itself is cut off cannot be prevented.

### 5.2 The Same Prefix and a More Specific Prefix

Hijacks fall into two kinds by the length of the announced prefix. Consider a legitimate owner that announces prefix P.

- **Same-prefix hijack:** The attacker also announces P itself. Each router picks one of the two routes with the route selection algorithm of Chapter 15, Section 5.5, so depending on local preference and AS-PATH length, only part of the Internet goes to the attacker.
- **Sub-prefix hijack:** The attacker announces a longer prefix contained in P. The two announcements are different prefixes, so they do not compete, and both enter the forwarding table. Destinations in that range match the attacker's more specific entry under the longest prefix matching of Chapter 13, Section 4.4, so regardless of route selection the traffic goes to the attacker at every router that received the announcement.

In Chapter 13, Section 5.2 longest prefix matching allowed an aggregated entry to coexist with more specific exception entries. In a hijack the same property becomes the attacker's weapon.

### 5.3 The 2008 YouTube Hijack

A case that the RIPE NCC analyzed from the records of its Routing Information Service (RIS) shows both kinds [16]. YouTube (AS36561) kept announcing 208.65.152.0/22 before, during, and after the event. The events of February 24, 2008 (UTC) are shown in Table 6.

| Time (UTC) | Event |
|:-----|:-----|
| 18:47 | Pakistan Telecom (AS17557) starts announcing 208.65.153.0/24, and one of its upstream providers, PCCW Global (AS3491), forwards it to the rest of the Internet. Routers around the world receive the announcement, and YouTube traffic goes to Pakistan. |
| 20:07 | YouTube starts announcing the same 208.65.153.0/24. |
| 20:18 | YouTube starts announcing 208.65.153.0/25 and 208.65.153.128/25. |
| 21:01 | AS3491 withdraws the prefixes originated by AS17557, which ends the /24 hijack. |

*Table 6. The course of the 2008 YouTube hijack*

Read in the terms of this chapter, each step is as follows.

1. **The sub-prefix hijack at 18:47:** 208.65.153.0/24 is a more specific prefix contained in YouTube's /22. A packet to 208.65.153.x matches both the /22 and the /24 entries, but under longest prefix matching it goes to the /24, that is, to AS17557. The RIPE NCC writes that Pakistan aimed to block the YouTube website, but as the announcement spread outward through AS3491, traffic from around the world was captured [16].
2. **The same-prefix contest at 20:07:** When YouTube announced the same /24, each router chose one of the two /24 routes by route selection. The RIPE NCC writes that BGP policy such as the shortest AS path decided the route, so AS17557 still attracted part of the traffic [16].
3. **More specific prefixes at 20:18:** The two /25s are longer than the /24, so under longest prefix matching the routers that received these announcements sent the traffic to YouTube [16]. The attacker's weapon was turned back against it.
4. **The withdrawal at 21:01:** The hijack finally ended when the attacker's upstream provider withdrew the announcement. It lasted 2 hours and 14 minutes from 18:47 to 21:01, and YouTube's first response came after 80 minutes.

### 5.4 Operational Countermeasure: Filtering

The oldest countermeasure is to filter the announcements received from neighbors. RFC 7454 recommends that, for announcements from customers, only the customer's prefixes be accepted and all others discarded [17]. In the 2008 event, too, the announcement would not have spread had AS3491 filtered its customer AS17557 against the prefixes assigned to that customer. RFC 7454 also recommends a limit on the number of routes accepted from a neighbor [17], and it records the practice that IPv4 prefixes longer than /24 and IPv6 prefixes longer than /48 are generally neither announced nor accepted on the Internet [17]. Because of this practice, when a /24 is hijacked, recovering it with more specific prefixes like the /25s of Section 5.3 does not work in many networks.

The limit of filtering is that it is hard for each operator to know reliably which prefix belongs to whom. RPKI, in Section 6, makes the owner of a prefix verifiable by cryptography.

> **Caution:** Filtering and the validation of Section 6 work only when the AS receiving announcements does them. However careful the victim of a hijack is, the announcement spreads if the ASes near the attacker do not filter. Routing security therefore depends not on one AS's configuration but on joint deployment by many ASes.

---

<br>

## 6. RPKI and Route Origin Validation

### 6.1 Structure of the RPKI

The **RPKI (Resource Public Key Infrastructure)** is a public key infrastructure for improving the security of Internet routing that lets the holder of address space authorize, in a verifiable form, which ASes may originate routes to its addresses [18]. The hierarchy of the RPKI follows the structure in which addresses are actually allocated [18]. IANA allocates address blocks to the Regional Internet Registries (RIRs), and the RIRs allocate them further to National Internet Registries, Local Internet Registries, and ISPs. At each step the allocating party issues the receiving party a **resource certificate**, which attests that it allocated that address block or AS number [18]. Where the certificates of Chapter 26, Section 3.5 bound a public key to a name, a resource certificate binds a public key to an address block.

> **Definition:** A **ROA (Route Origin Authorization)** is an RPKI object, signed by the holder of an address block with the key of its resource certificate, that explicitly authorizes a single AS to originate routes to one or more prefixes.

A ROA contains the authorized AS number and a list of prefixes, and each prefix may optionally carry a **maximum length (maxLength)** [19]. With a maximum length, the ROA authorizes the prefix and its sub-prefixes that are longer but no longer than the maximum length. The maximum length must be at least the prefix length and at most 32 for IPv4 or 128 for IPv6; if it is absent, only the exact prefix is authorized [19]. The format of ROAs is defined by RFC 9582 of May 2024 [19].

### 6.2 Route Origin Validation (ROV)

Route origin validation uses the contents of ROAs whose signatures have been validated. One such entry is called a **VRP (Validated ROA Payload)** and consists of (IP address, prefix length, maximum length, origin AS number) [20].

> **Definition:** **Route origin validation (ROV)** is the procedure that compares the prefix and origin AS of a route received over BGP with the VRPs and classifies the route as Valid, Invalid, or NotFound.

The **origin AS** of a route is, when the last segment of the AS-PATH is an AS sequence, its rightmost AS, that is, the AS that first announced the route [20]. In Chapter 15, Section 5.3 each AS added its own number to the front of the list when passing an announcement on, so the AS left at the right end is the one that started the route. RFC 6811 defines the outcomes through two relations [20].

- **Covered:** The VRP's prefix length is at most the route's prefix length, and the two addresses agree over the VRP's prefix length. In other words, the route's prefix equals the VRP's prefix or is a sub-prefix of it.
- **Matched:** The VRP covers the route's prefix, the route's prefix length is at most the VRP's maximum length, and the route's origin AS equals the VRP's AS.

| Outcome | Condition |
|:-----|:-----|
| NotFound | No VRP covers the route's prefix. |
| Valid | At least one VRP matches the route's prefix. |
| Invalid | Some VRP covers the route's prefix, but no VRP matches it. |

*Table 7. The three outcomes of route origin validation*

How the outcome is used is each AS's policy, and dropping Invalid routes filters out both kinds of hijack in Section 5.2. NotFound means an address for which no ROA has been made yet, so it is usually not dropped. Dropping NotFound routes would make even legitimate addresses without ROAs unreachable.

**Example.** Assume the RPKI existed in 2008 and YouTube had made a ROA corresponding to the single VRP (208.65.152.0/22, maximum length 22, AS36561). Classify the following five routes. 198.51.100.0/24 is an address block reserved for use in documentation examples.

```python
from ipaddress import ip_network as net

# VRP: (prefix, maxLength, origin AS)
vrps = [(net("208.65.152.0/22"), 22, 36561)]

def rov(prefix, origin):
    p = net(prefix)
    covered = [v for v in vrps if p.subnet_of(v[0])]
    if not covered:
        return "NotFound"
    for vp, maxlen, asn in covered:
        if p.prefixlen <= maxlen and origin == asn:
            return "Valid"
    return "Invalid"

tests = [("208.65.152.0/22", 36561),
         ("208.65.153.0/24", 17557),
         ("208.65.153.0/24", 36561),
         ("208.65.153.0/25", 36561),
         ("198.51.100.0/24", 17557)]
for prefix, origin in tests:
    print(prefix, origin, rov(prefix, origin))
```

`rov` transcribes Table 7. `subnet_of` checks whether the route's prefix equals the VRP's prefix or is a sub-prefix of it, that is, the covered relation, and the function returns Valid if any covering VRP also matches in length and AS. The output is as follows.

```text
208.65.152.0/22 36561 Valid
208.65.153.0/24 17557 Invalid
208.65.153.0/24 36561 Invalid
208.65.153.0/25 36561 Invalid
198.51.100.0/24 17557 NotFound
```

AS17557's /24 is covered by the VRP, but its length 24 exceeds the maximum length 22 and its AS differs, so it is Invalid, and a router doing ROV would have dropped the announcement of 18:47. Note that YouTube's own /24 and /25s are also Invalid. Because the ROA authorizes only the /22, responding with more specific prefixes as in Section 5.3 would require ROAs for those prefixes first. Under this ROA the hijack is filtered in the first place, so such a response is unnecessary.

### 6.3 Maximum Length and Forged Origins

ROV checks only the origin. RFC 6811 states that it does not stop manipulation in the middle of the path and that an attacker passes by appending the legitimate origin AS to the end of a forged announcement [20]. In the example of Section 6.2, if AS17557 announces 208.65.152.0/22 with the AS-PATH "17557 36561", the origin is AS36561, so the route is Valid. It falsely claims that AS17557 is a neighbor of AS36561, but ROV cannot tell. In this case the attacker's route competes with the legitimate route for the same prefix and its AS-PATH is one hop longer, so the traffic it attracts shrinks to the part where it wins route selection.

If a ROA's maximum length is generous, however, a forged origin can even carry out a sub-prefix hijack. In the example of RFC 9319, AS64496 announces only 192.168.0.0/16 and 192.168.225.0/24 but made a single ROA (192.168.0.0/16, maximum length 24, AS64496) [21]. If the attacker AS64511 announces 192.168.0.0/24 with the AS-PATH "64511 64496", the following happens.

1. The origin AS is 64496 and the length 24 is within the maximum length, so the route is Valid.
2. The legitimate owner does not announce 192.168.0.0/24, so no announcement competes with this /24.
3. Under longest prefix matching, traffic to 192.168.0.x follows the attacker's /24 instead of the legitimate /16 route [21].

Had the owner made minimal ROAs authorizing only the prefixes it actually announces, namely (192.168.0.0/16, maximum length 16) and (192.168.225.0/24, maximum length 24), the attacker's /24 would be covered by the /16 VRP but fail the length check and be Invalid. RFC 9319 therefore recommends that operators avoid using the maximum length in ROAs [21].

> **Key Point:** ROV checks only who may originate a prefix. With minimal ROAs, sub-prefix hijacks are stopped even with a forged origin, but announcing the same prefix with a forged origin and manipulating the middle of the path are left to path validation.

### 6.4 Path Validation: BGPsec and ASPA

**BGPsec** is a BGP extension defined by RFC 8205 in September 2017, in which each AS that propagates an UPDATE message adds a digital signature [22]. Each signature includes the number of the next AS to which the UPDATE is sent [22], so each link of the AS-PATH is vouched for by the signature of the AS at its front. For AS17557 to forge "17557 36561" in Section 6.3, it would need a signature saying that AS36561 sends to AS17557, which AS17557 cannot produce without AS36561's private key. When an UPDATE is sent to an AS that does not support BGPsec, however, it must be converted to an unsigned UPDATE, and from that point the assurance that the route actually passed through the listed ASes is lost [22]. For the whole path to be vouched for, every AS on the path must support BGPsec.

**ASPA (Autonomous System Provider Authorization)** is a lighter approach in which each AS registers the set of its upstream provider ASes as an RPKI object [23]. An AS that receives a route checks whether the AS-PATH is plausible given the registered customer and provider relationships. For example, a route received from a customer or peer must have been passed, from the origin along the path, by each AS to its provider, so a segment where an AS that registered an ASPA passed the route to an AS not in its provider list is judged anomalous. The procedure aims to detect and mitigate route leaks and AS-PATH manipulation [23].

> **Definition:** A **route leak** is the propagation of a route announcement beyond its intended scope, violating the policies of the sender, the receiver, or an AS along the path.

RFC 7908 gives, as the first type of route leak, a multihomed customer passing a route received from one provider unchanged to another provider [24]. Chapter 15, Section 5.7 said that the multihomed access ISP X must not advertise the route XCY to B; violating that is exactly this type. Such a leak can happen on a route whose signatures are all valid, so BGPsec cannot catch it. If C has registered its provider list with an ASPA, however, then in the route "X C Y" that B receives from its customer X, the segment where C passed the route to X is not a climb from customer to provider, because X is not in C's provider list. B can judge the route anomalous. AS-PATH verification with ASPA is, as of December 2026, an Internet-Draft still being standardized in the IETF [23].

| Technique | What it checks | What it stops | Condition for deployment |
|:-----|:-----|:-----|:-----|
| Filtering | The list of prefixes a neighbor may announce | Wrong announcements from customers | Each AS must know its customers' prefixes |
| ROV | The route's prefix and origin AS | Hijacks with a different origin, sub-prefix hijacks under minimal ROAs | Address holders make ROAs and receiving ASes classify routes |
| BGPsec | A signature on each link of the AS-PATH | Forged AS-PATHs | Every AS on the path must support it |
| ASPA | Customer and provider relationships along the AS-PATH | Route leaks, some forged paths | Each AS registers its providers |

*Table 8. Comparison of BGP security techniques*

---

<br>

## Concept Applications

| Situation | Concept to apply | Judgment |
|:-----|:-----|:-----|
| A server's certificate private key has leaked, and an attacker has been recording the server's HTTPS traffic for a year | Forward secrecy (Section 1.2) | Sessions that used the RSA key transport of Chapter 26, Section 6.3 can be decrypted, but TLS 1.3 (EC)DHE sessions cannot, because their one-time secrets were erased. Revoke the certificate and change the key to prevent impersonation from now on. |
| An implementation uses the same AES-GCM nonce for every record | No nonce reuse (Section 2.4) | Confidentiality collapses and even the integrity key is exposed. Form nonces as TLS 1.3 does, by XORing the sequence number with write_iv. |
| The client sent only an X25519 key share, but the server supports only other groups | HelloRetryRequest (Section 3.2) | The server names a group in a HelloRetryRequest and the client sends again, adding one round trip. |
| A domain owner wants to know whether a certificate it did not request has been issued | CT monitor (Section 4.2) | Watch the CT logs with a monitor and look for certificates issued for the domain. |
| An AS announced a /24 inside another company's /22 | Sub-prefix hijack (Section 5.2) and ROV (Section 6.2) | Longest prefix matching draws all the traffic for that /24. If the owner made minimal ROAs and the receiving AS does ROV, the route is dropped as Invalid. |
| A multihomed customer passed one provider's route to another provider | Route leak (Section 6.4) | The origin is legitimate, so ROV cannot catch it. Checking customer and provider relationships with the ASPAs of the ASes on the path can detect it. |

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| TLS 1.3 kept the cipher suites that use CBC and only fixed the padding check. | **F.** The symmetric encryption algorithms left in TLS 1.3 are all AEAD. |
| AEAD authenticated decryption returns the decrypted plaintext even when the tag is wrong. | **F.** If any input was modified, it returns only FAIL. |
| In TLS 1.3 the server's certificate and CertificateVerify travel encrypted. | **T.** All handshake messages after the ServerHello are protected with keys derived from the handshake traffic secret. |
| Stealing a server's private key allows decryption of all past TLS 1.3 (EC)DHE sessions with that server. | **F.** The private key was used only for signatures and the one-time Diffie-Hellman secrets were erased, so forward secrecy holds. |
| A TLS 1.3 connection resumed with a PSK alone has forward secrecy. | **F.** Forward secrecy requires using the PSK together with (EC)DHE. |
| CT logs prevent CAs from misissuing certificates. | **F.** Logs do not prevent issuance; they make issued certificates public so that misissuance can be found. |
| An inclusion proof in a CT log with a million entries needs about 20 hashes. | **T.** The proof length is about the tree height, ⌈log₂ 1,000,000⌉ = 20. |
| A route for a prefix that no VRP covers is classified Invalid by ROV. | **F.** If no VRP covers it, the outcome is NotFound. |
| A route that passed ROV actually traveled through the ASes listed in its AS-PATH. | **F.** ROV checks only the origin, and an attacker passes by appending the legitimate origin to the end of the path. |
| BGPsec vouches for the whole path even if only some ASes on the path support it. | **F.** At an AS without support the UPDATE becomes unsigned, and the assurance is lost from there on. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| TLS 1.3 | Standardized in RFC 8446 (2018) and revised in RFC 9846 (2026), it removed CBC, RC4, RSA key transport, compression, and renegotiation and kept only AEAD and (EC)DHE. |
| Forward secrecy | The property that past sessions stay hidden even if a long-term private key leaks later; it comes from one-time (EC)DHE key agreement and is absent with RSA key transport. |
| AEAD | Produces a ciphertext and tag from a key, nonce, plaintext, and associated data, and on decryption returns only FAIL if the tag is wrong. |
| Nonce | Must not be used twice with the same key; TLS 1.3 forms a nonce for each record by XORing the 64-bit sequence number with write_iv. |
| Cipher suite | Fixes only the pair of an AEAD and the hash for HKDF; there are five, including AES-GCM and ChaCha20-Poly1305. |
| 1-RTT handshake | The ClientHello carries a key share in advance, so the server sends everything up to the certificate and Finished at once and the handshake ends in one round trip. |
| CertificateVerify and Finished | The signature over the transcript hash proves possession of the private key, and the MAC authenticates the handshake and the keys. |
| HelloRetryRequest | If the client's key share group does not match, the server names a group and has the client send again, adding one round trip. |
| Key schedule | HKDF extraction makes the Early Secret, Handshake Secret, and Main Secret in turn and derives different traffic keys for each stage and direction. |
| Downgrade protection | When negotiating TLS 1.2 or below, the server puts a DOWNGRD marker in the last 8 bytes of its random, which the ServerKeyExchange signature protects when one-time key exchange is used. |
| Hybrid key agreement | RFC 10024 (2026) defines groups combining ML-KEM with ECDHE, which stay secure as long as either component remains secure. |
| Certificate Transparency | Records issued certificates in append-only public logs and has logs promise inclusion with SCTs, so misissuance cannot be hidden. |
| Merkle trees and proofs | A leaf is HASH(0x00 \|\| entry) and an internal node is HASH(0x01 \|\| left \|\| right); inclusion and consistency proofs take about log₂ n hashes. |
| Prefix hijacking | Draws traffic by announcing a prefix without authority; announcing a sub-prefix wins through longest prefix matching regardless of route selection. |
| 2008 YouTube case | AS17557's /24 beat YouTube's /22, YouTube responded with the same /24 and two /25s, and AS3491's withdrawal ended it. |
| Filtering | Accept only a customer's own prefixes from that customer, limit the number of routes, and generally do not accept prefixes longer than IPv4 /24 or IPv6 /48. |
| RPKI and ROA | Resource certificates follow the address allocation structure, and the address holder signs an authorization saying which AS may originate routes. |
| ROV | NotFound if no VRP covers the route, Valid if a covering VRP also matches in length and origin, Invalid if covered but not matched. |
| Maximum length and forged origins | A generous maximum length makes sub-prefix hijacks with a forged origin Valid, so minimal ROAs are used. |
| BGPsec and ASPA | BGPsec has each AS sign including the next AS but needs every AS to support it; ASPA finds route leaks and path manipulation from registered providers. |

---

<br>

## Self-Check Questions

1. **Known attacks:** The TLS record of Chapter 26 computes a MAC and then encrypts the data and the MAC together with CBC. (a) Explain, from the receiver's order of processing, why a padding oracle attack is possible in this order. (b) Explain why the attack does not work with AEAD.

   <details>
   <summary>Answer</summary>

   (a) The receiver must first decrypt and strip the padding before it can check the MAC. If its reaction to bad padding differs even slightly from its reaction to a bad MAC, in processing time or errors, the attacker sends manipulated ciphertexts many times and learns the plaintext from the difference. (b) AEAD authenticated decryption releases the plaintext only after checking the tag and returns only FAIL for modified input, so intermediate results such as the state of the padding are not exposed.

   </details>

2. **Nonce computation:** With write_iv equal to 00 11 22 33 44 55 66 77 88 99 aa bb in hexadecimal, find the nonce of the record with (a) sequence number 5 and (b) sequence number 256. (c) What happens at the receiver if an attacker delivers the two records with sequence numbers 5 and 6 in swapped order?

   <details>
   <summary>Answer</summary>

   (a) Since 5 = 0x05, only the last byte changes, to bb XOR 05 = be, giving 00 11 22 33 44 55 66 77 88 99 aa be. (b) Since 256 = 0x0100, the second-to-last byte becomes aa XOR 01 = ab, giving 00 11 22 33 44 55 66 77 88 99 ab bb. (c) The receiver decrypts the first record to arrive with the nonce for sequence number 5, but that record was encrypted with the nonce for sequence number 6, so the tag check fails. The receiver detects the tampering and closes the connection.

   </details>

3. **Handshake time:** The RTT is 50 ms; ignore processing and transmission times. When an HTTP request is sent over a new TCP connection, find when the first response starts to arrive for (a) the TLS of Chapter 26, Section 6.3, (b) TLS 1.3, and (c) TLS 1.3 when a HelloRetryRequest is needed. The third segment of the TCP handshake is sent with the next message.

   <details>
   <summary>Answer</summary>

   (a) TCP takes 1 RTT, the TLS handshake 2 RTT, and the request and response 1 RTT, for 4 RTT = 200 ms. (b) The TLS 1.3 handshake takes 1 RTT, so 3 RTT = 150 ms. (c) The HelloRetryRequest adds one round trip, giving 4 RTT = 200 ms, the same as (a).

   </details>

4. **Forward secrecy:** Trudy recorded two HTTPS sessions with a server. Session A sent the PMS encrypted with the server's RSA public key as in Chapter 26, Section 6.3, and session B used TLS 1.3 (EC)DHE. A month later Trudy stole the private key of the server certificate. (a) State which sessions Trudy can decrypt, with reasons. (b) What can Trudy do from now on with the stolen private key?

   <details>
   <summary>Answer</summary>

   (a) Only session A. Trudy can decrypt the encrypted PMS from the recorded handshake with the private key and, with the two nonces that crossed in plaintext, compute the master secret and session keys. In session B the private key was used only for the signature in CertificateVerify, and the session key was computed from Diffie-Hellman secrets that the two parties used only in that connection and then erased, so it cannot be recomputed. (b) In connections made from now on Trudy can produce valid signatures in CertificateVerify and impersonate the server. Forward secrecy protects only the past, so the certificate must be revoked and the key changed.

   </details>

5. **Inclusion proof:** A CT log has the 8 entries d0-d7. Call the leaf hashes L0-L7, the parent of L0 and L1 N01, the parent of N01 and N23 N0123, and so on. (a) List the nodes in the inclusion proof of d5, starting nearest the leaf. (b) Give the order in which the verifier recomputes the root. (c) For n = 1,000 entries, about how long is an inclusion proof?

   <details>
   <summary>Answer</summary>

   (a) Three nodes: d5's sibling leaf L4, N67, the sibling of its parent N45, and N0123, the sibling of the next parent N4567. (b) Compute L5 = HASH(0x00 || d5), then N45 = HASH(0x01 || L4 || L5), N4567 = HASH(0x01 || N45 || N67), and the root = HASH(0x01 || N0123 || N4567), and compare it with the root the log signed. Since d5 is a right child, L4 goes on the left; since N45 is a left child, N67 goes on the right; and since N4567 is a right child, N0123 goes on the left. (c) ⌈log₂ 1,000⌉ = 10, so about 10 hashes.

   </details>

6. **ROV outcomes:** There are two VRPs, (203.0.113.0/24, maximum length 24, AS64500) and (198.51.100.0/24, maximum length 25, AS64501). Classify the following routes. (a) 203.0.113.0/24, AS-PATH "64510 64500" (b) 203.0.113.128/25, origin AS64500 (c) 198.51.100.0/25, origin AS64501 (d) 198.51.100.128/25, origin AS64502 (e) 192.0.2.0/24, origin AS64502. Also explain why (a) may be a hijack, and why the second VRP is dangerous if the holder of 198.51.100.0/24 does not announce the two /25s.

   <details>
   <summary>Answer</summary>

   (a) The origin is the rightmost AS64500, and the length and AS match, so Valid. (b) The first VRP covers it, but the length 25 exceeds the maximum length 24, so Invalid. (c) The second VRP covers it, the length 25 is within the maximum length, and the AS matches, so Valid. (d) The second VRP covers it, but the origin AS64502 differs, so Invalid. (e) No VRP covers it, so NotFound. ROV checks only the origin, so (a) may be a forgery in which AS64510 pretends to be a neighbor of AS64500 by appending AS64500 to the end of the path. If the holder does not announce the /25s but the VRP authorizes down to /25, an attacker announcing 198.51.100.0/25 with a forged origin AS64501 is Valid and, with no competing announcement, draws half of the /24's traffic through longest prefix matching. Minimal ROAs without a maximum length are recommended for this reason.

   </details>

---

<br>

## References

1. E. Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3," RFC 8446, Aug. 2018. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8446
2. E. Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3," RFC 9846, Jul. 2026. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9846
3. Y. Sheffer, R. Holz, and P. Saint-Andre, "Summarizing Known Attacks on Transport Layer Security (TLS) and Datagram TLS (DTLS)," RFC 7457, Feb. 2015. [Online]. Available: https://www.rfc-editor.org/rfc/rfc7457
4. E. Rescorla, M. Ray, S. Dispensa, and N. Oskov, "Transport Layer Security (TLS) Renegotiation Indication Extension," RFC 5746, Feb. 2010. [Online]. Available: https://www.rfc-editor.org/rfc/rfc5746
5. A. Popov, "Prohibiting RC4 Cipher Suites," RFC 7465, Feb. 2015. [Online]. Available: https://www.rfc-editor.org/rfc/rfc7465
6. K. Moriarty and S. Farrell, "Deprecating TLS 1.0 and TLS 1.1," BCP 195, RFC 8996, Mar. 2021. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8996
7. D. McGrew, "An Interface and Algorithms for Authenticated Encryption," RFC 5116, Feb. 2008. [Online]. Available: https://www.rfc-editor.org/rfc/rfc5116
8. Y. Nir and A. Langley, "ChaCha20 and Poly1305 for IETF Protocols," RFC 8439, Jun. 2018. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8439
9. H. Krawczyk and P. Eronen, "HMAC-based Extract-and-Expand Key Derivation Function (HKDF)," RFC 5869, May 2010. [Online]. Available: https://www.rfc-editor.org/rfc/rfc5869
10. National Institute of Standards and Technology, "Module-Lattice-Based Key-Encapsulation Mechanism Standard," FIPS 203, Aug. 2024. [Online]. Available: https://csrc.nist.gov/pubs/fips/203/final
11. K. Kwiatkowski, P. Kampanakis, B. E. Westerbaan, and D. Stebila, "Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3," RFC 10024, Aug. 2026. [Online]. Available: https://www.rfc-editor.org/info/rfc10024
12. B. Laurie, A. Langley, and E. Kasper, "Certificate Transparency," RFC 6962, Jun. 2013. [Online]. Available: https://www.rfc-editor.org/rfc/rfc6962
13. B. Laurie, E. Messeri, and R. Stradling, "Certificate Transparency Version 2.0," RFC 9162, Dec. 2021. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9162
14. Google, "Chrome Certificate Transparency Policy." Accessed: Dec. 20, 2026. [Online]. Available: https://googlechrome.github.io/CertificateTransparency/ct_policy.html
15. Univ. of California, Berkeley, "BGP Implementation and Issues," CS 168 Textbook. Accessed: Dec. 20, 2026. [Online]. Available: https://textbook.cs168.io/routing/bgp-implementation.html
16. RIPE NCC, "YouTube Hijacking: A RIPE NCC RIS case study," Mar. 17, 2008. [Online]. Available: https://www.ripe.net/publications/news/youtube-hijacking-a-ripe-ncc-ris-case-study/
17. J. Durand, I. Pepelnjak, and G. Doering, "BGP Operations and Security," BCP 194, RFC 7454, Feb. 2015. [Online]. Available: https://www.rfc-editor.org/rfc/rfc7454
18. M. Lepinski and S. Kent, "An Infrastructure to Support Secure Internet Routing," RFC 6480, Feb. 2012. [Online]. Available: https://www.rfc-editor.org/rfc/rfc6480
19. J. Snijders, B. Maddison, M. Lepinski, D. Kong, and S. Kent, "A Profile for Route Origin Authorizations (ROAs)," RFC 9582, May 2024. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9582
20. P. Mohapatra, J. Scudder, D. Ward, R. Bush, and R. Austein, "BGP Prefix Origin Validation," RFC 6811, Jan. 2013. [Online]. Available: https://www.rfc-editor.org/rfc/rfc6811
21. Y. Gilad, S. Goldberg, K. Sriram, J. Snijders, and B. Maddison, "The Use of maxLength in the Resource Public Key Infrastructure (RPKI)," BCP 185, RFC 9319, Oct. 2022. [Online]. Available: https://www.rfc-editor.org/rfc/rfc9319
22. M. Lepinski and K. Sriram, Eds., "BGPsec Protocol Specification," RFC 8205, Sep. 2017. [Online]. Available: https://www.rfc-editor.org/rfc/rfc8205
23. A. Azimov, E. Bogomazov, R. Bush, K. Patel, J. Snijders, and K. Sriram, "BGP AS_PATH Validation Based on Autonomous System Provider Authorization (ASPA) Objects," Internet-Draft draft-ietf-sidrops-aspa-verification-34, Dec. 2026. [Online]. Available: https://www.ietf.org/archive/id/draft-ietf-sidrops-aspa-verification-34.html
24. K. Sriram, D. Montgomery, D. McPherson, E. Osterweil, and B. Dickson, "Problem Definition and Classification of BGP Route Leaks," RFC 7908, Jun. 2016. [Online]. Available: https://www.rfc-editor.org/rfc/rfc7908
