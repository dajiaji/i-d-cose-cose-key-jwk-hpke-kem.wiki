# COSE Key and JSON Web Key Representation for Key Encapsulation Mechanisms (KEM) of Hybrid Public Key Encryption (HPKE)

# Abstract
この文書は、HPKEのKEMで用いる鍵情報をJWKあるいはCOSE Keyで表現するための拡張仕様を定義するものである。

# Introduction

The Internet Research Task Force (IRTF)が標準化したハイブリッド公開鍵暗号方式(HPKE)は、ECHやODoH、OHTTPなど既に複数の通信プロトコル仕様で採用されている。HPKE自体は通信プロトコルから独立しているため、今後は、通信プロトコルに限らず多様なアプリケーションにおけるEnd-to-End暗号の標準方式として広く活用されることが期待されている。

HPKEにおいて、送信者は予め受信者がサポートするKEMとその公開鍵、サポートするKDFやAEADのアルゴリズム集合を知っておく必要がある。例えばECHでは、この情報をHpkeKeyConfigという構造体として定義している。この情報の共有方法は規格のアウトオブスコープになっているが、DNSのHTTPS RR等を介して送信者が予め取得しておくことを想定してる。

この文書では、このECHにおけるHpkeKeyConfigに相当するHPKEの受信者情報を、COSE KeyおよびJSON Web Key(JWK)で表現する方法を定義する。具体的には、(1)鍵導出に利用できる既存のキータイプにHPKE受信者情報を定義するための鍵パラメータの定義と、(2)将来的に規定されるポスト量子公開鍵暗号のKEMも収容可能な汎用的なHPKEのためのキータイプの定義を行う。

アプリケーション層での公開鍵共有方法として広く普及しているJWKおよびそのバイナリ表現であるCOSE KeyにHPKE関連情報を含められるようにすることで、Webアプリケーションでの公開鍵暗号の活用が促進されることが期待できる。

# Conventions and Definitions
--

# Common Key Parameters for HPKE KEM

HPKEの受信者情報を定義する以下の共通鍵パラメータを定義する。

## Parameters for JWK

### "kem" (KEM Identifier) Parameter

### "kdfs" (Supported KDF identifiers) Parameter

### "aeads" (Supported AEAD identifiers) Parameter

## Parameters for COSE_Key


 

# Generic Key Type for HPKE KEM
--

# Security Considerations
--

# IANA Considerations
--

# Normative References
--

# References
- https://www.rfc-editor.org/rfc/rfc8037
- https://www.rfc-editor.org/rfc/rfc8812