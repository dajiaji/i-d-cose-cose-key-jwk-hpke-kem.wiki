# COSE Key and JSON Web Key Representation for Key Encapsulation Mechanisms (KEM) of Hybrid Public Key Encryption (HPKE)

# Abstract
この文書は、HPKEのKEMで用いる鍵情報をJWKあるいはCOSE Keyで表現するための拡張仕様を定義するものである。

# Introduction

この文書は、HPKEのKEMで用いる鍵情報をJWKあるいはCOSE Keyで表現するための拡張仕様を定義するものである。

The Internet Research Task Force (IRTF)が標準化したハイブリッド公開鍵暗号方式(HPKE)は、既にECHやODoH、OHTTPなど複数の通信プロトコル仕様で採用されている。HPKE自体は通信プロトコルから独立しているため、通信プロトコルに限らず様々なアプリケーションでEnd-to-End暗号の標準方式として広く活用できるものである。

HPKEにおいて、送信者は予め受信者がサポートするKEMとその公開鍵、サポートするKDFやAEADのアルゴリズム集合を知っておく必要がある。例えばECHでは、この情報をHpkeKeyConfigという構造体として定義している。この情報の共有方法は規格のアウトオブスコープになっているが、DNSのHTTPS RR等を介して送信者が予め取得しておくことを想定してる。

この文書では、このECHにおけるHpkeKeyConfigに相当するHPKEの受信者情報を、COSE KeyおよびJSON Web Key(JWK)で表現する方法を定義する。具体的には、(1)鍵導出に利用できる既存のキータイプにHPKE受信者情報を定義するための鍵パラメータの定義と、(2)将来的に規定されるポスト量子公開鍵暗号のKEMも収容可能な汎用的なHPKEのためのキータイプの定義を行う。

アプリケーション層での公開鍵表現として広く普及しているJWKおよびそのバイナリ表現であるCOSE KeyにHPKE関連情報を含められるようにすることで、多種多様なWebアプリケーションや、リソースの制限されたデバイス向けのシステムでHPKEの利用を促進する。

# Conventions and Definitions
--

# Common Key Parameter for HPKE KEM

JWK および COSE_KeyのためのHPKE受信者情報を新たな共通鍵パラメータとして定義する。これを鍵導出に利用できる鍵への追加属性として利用する。
加えて、既存の鍵パラメータの扱いについても規定する。

## JWK Parameter

JWK向けに新たに定義する鍵パラメータは以下の通りである。

- "hkc" (HPKE Key Configuration): このパラメータは、以下の3つの属性で構成されるオブジェクトを値として持つHPKE受信者情報を含む。HPKEのKEMで使うJWKは、このパラメータを含まなければならない。
  - "kem": この鍵に関連付けられたKEM ID。HPKEのIANAレジストリに登録された2バイト長のunsigned integer値。
  - "kdfs": サポートしているKDF IDのリスト。HPKEのIANAレジストリに登録された2バイト長のunsigned integer値の配列。
  - "aeads": サポートしているAEAD IDのリスト。HPKEのIANAレジストリに登録された2バイト長のunsigned integer値の配列。

既存の鍵パラメータをHPKE KEMのための鍵表現に利用する際の制約は以下のとおりである。

- "alg": 以下のいずれかの値をとる。省略された場合には、"HPKE-v1-Base"として扱わなければならない。
    - "HPKE-v1-Base"
    - "HPKE-v1-PSK"
    - "HPKE-v1-Auth"
    - "HPKE-v1-AuthPSK" 
- "use": この属性は指定すべきではない。指定する場合には、"enc"を指定しなければならない。
- "key_ops": この属性は指定すべきではない。指定する場合には、"deriveKey"あるいは"deriveBit"、あるいは両方を指定しなければならない。
- etc.

## COSE Key Common Parameter

COSE_Key向けの鍵パラメータを定義する。

- hkc (HPKE Key Configuration): このパラメータは、上記JWKの"hkc"と同じ情報を含む以下のHPKE_Key_Configurationと名付けられた配列構造を値として持つ。The CDDL grammar describing the HPKE_Key_Configuration structure is:

~~~
HPKE_Key_Configuration = [
    kem: uint,              ; KEM identifier
    kdfs: uint / [+uint],   ; KDF identifiers
    aeads: uint / [+uint],  ; AEAD identifiers
]
~~~

~~~
   +---------+----------------+-------------+----------------------+
   | Name    | CBOR Type      | Value       | Description          |
   |         |                | Registry    |                      |
   +---------+----------------+-------------+----------------------+
   | kem     | uint           | HPKE KEM    | The KEM identifier   |
   |         |                | Identifiers | bound to the key     |
   |         |                |             |                      |
   | kdfs    | uint / [+uint] | HPKE KDF    | The KDF identifiers  |
   |         |                | Identifiers | supported by the     |
   |         |                |             | recipient            |
   |         |                |             |                      |
   | aeads   | uint / [+uint] | HPKE AEAD   | The AEAD identifiers |
   |         |                | Identifiers | supported by the     |
   |         |                |             | recipient            |
   |         |                |             |                      |
   +---------+----------------+-------------+----------------------+
~~~

既存の鍵パラメータをHPKE KEMのための鍵表現に利用する際の制約は以下のとおりである。

- alg(3): 以下のいずれかの値をとる。省略された場合には、"HPKE-v1-Base"として扱わなければならない。
  - HPKE-v1-Base (T.B.D.)
  - HPKE-v1-PSK (T.B.D.)
  - HPKE-v1-Auth (T.B.D.)
  - HPKE-v1-AuthPSK (T.B.D.)
- key_ops(4): この属性は指定すべきではない。指定する場合には、"deriveKey"あるいは"deriveBit"、あるいは両方を指定しなければならない。
- etc.

# Generic Key Type for HPKE KEM

## Key Type "HPKE-KEM" for JWK

HPKEのKEMに用いられる秘密鍵と公開鍵であることを表す新しい鍵タイプ(kty)値として"HPKE-KEM"を新たに定義する。
この鍵タイプを持つ鍵は、以下のパラメータを持つ。

- The parameter "kty" MUST be "HPKE-KEM".
- The parameter "hkc" MUST be present and contains the HPKE Key Configuration defined in Section X.X.
- The parameter "pub" MUST be present and contains the public key encoded using the base64url [RFC4648] encoding.
- The parameter "priv" MUST be present if the key is private key and contains the private key encoded using the base64url [RFC4648] encoding. 

## Key Type HPKE-KEM(T.B.D.) for COSE_Key

HPKEのKEMに用いられる秘密鍵と公開鍵であることを表す新しいkty(1)値としてHPKE-KEM(T.B.D.)を新たに定義する。
この鍵タイプを持つ鍵は、以下のパラメータを持つ。

- The parameter kty(1) MUST be HPKE-KEM(T.B.D).
- The parameter hkc(T.B.D.) MUST be present and contains the HPKE Key Configuration defined in Section X.X.
- The parameter pub(T.B.D.) MUST be present and contains the public key encoded using the base64url [RFC4648] encoding.
- The parameter priv(T.B.D.) MUST be present if the key is private key and contains the private key encoded using the base64url [RFC4648] encoding.

# Security Considerations
--

# IANA Considerations
--

# Normative References
--

# Appendix A. Examples

## A.1. JWK for DHKEM(X25519, KDF-SHA-256) Public Key with Key Type "OKP"

```

```

## A.2. JWK for DHKEM(X25519, KDF-SHA-256) Private Key with Key Type "OKP"

```

```

## A.3. JWK for DHKEM(X448, KDF-SHA-512) Public Key with Key Type "HPKE"

```

```

## A.4. JWK for DHKEM(X448, KDF-SHA-512) Private Key with Key Type "HPKE"

```

```

## A.5. COSE_Key for DHKEM(X25519, KDF-SHA-256) Public Key with Key Type "OKP"

```

```

## A.6. COSE_Key for DHKEM(X25519, KDF-SHA-256) Private Key with Key Type "OKP"

```

```

## A.7. COSE_Key for DHKEM(X448, KDF-SHA-512) Public Key with Key Type "HPKE"

```

```

## A.8. COSE_Key for DHKEM(X448, KDF-SHA-512) Private Key with Key Type "HPKE"

```

```

# References
- https://www.rfc-editor.org/rfc/rfc8037
- https://www.rfc-editor.org/rfc/rfc8812