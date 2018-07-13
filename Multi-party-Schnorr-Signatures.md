Simple Schnorr Signature
========================

In this section we describe a multiparty Schnorr signature scheme for
elliptic curves based on the work of Boneh et al. (*[Compact Multi-Signatures for Smaller Blockchains](https://eprint.iacr.org/2018/483.pdf) section 5.1*). The same protocol can be found also in the MuSig paper (*[Simple Schnorr Multi-Signatures with Applications to Bitcoin](https://eprint.iacr.org/2018/068.pdf)*).

We first start by presenting Schnorr signature algorithm:  

The public parameters are (𝔾, *g*, *G*) where 𝔾 is a group defined by
elliptic curve, *q* is the order of the groups and *G* is the generator
of the group. 
To generate a key pair Alice chooses a private signing key
*x* from the allowed set and the corresponding public key will be
*Y* = *x* ⋅ *G*. 
To sign a message *m* Alice chooses a random number *k*
from the allowed set ℤ<sub>*q*</sub>. 

Let *R* = *k* ⋅ *G*,
*c* = *H*(*Y*||*R*||*m*) where *H* is a cryptographic hash function
*H* : {0, 1}<sup>\*</sup> → ℤ<sub>*q*</sub>. Alice calculates
*s* = *k* + *xc* and outputs the signature (*R*, *s*). Validation is checked simply by:

*s* ⋅ *G* = *R* + *c* ⋅ *Y*

 This is a key-prefixed variant of the scheme where the public key is
hashed together with *R*, *m*.  

Multiparty Schnorr Signature
============================

Multiparty Schnorr signature scheme, also called multi-signature scheme
is a set of protocols between *n* parties such that they can jointly
sign a message. The specific protocol we describe uses hash functions
*H*<sub>0</sub>, *H*<sub>1</sub>, *H*<sub>2</sub> : {0, 1}<sup>\*</sup> → ℤ<sub>*q*</sub>.
These hash functions can be constructed from a single one using proper
domain separation The parameters are the same as in the case of single
signer signature: (𝔾, *g*, *G*). 

**Key Generation:** Each party chooses *x* and computes
*Y* = *x* ⋅ *G*.  
**Key Aggregation:** Compute 
*a**p**k* ← <img align="middle" src="https://latex.codecogs.com/gif.latex?%24%7B%5Cprod_%7Bi%3D1%7D%5E%7Bn%7D%7D%24"/> *H*<sub>1</sub>(*Y*<sub>*i*</sub>, {*Y*<sub>1</sub>, ..., *Y*<sub>*n*</sub>}) ⋅ *Y*<sub>*i*</sub>

**Signing:** Signing is an interactive three round protocol: 
 
*Round 1:* This is a commitment round. Party *i* chooses
*r*<sub>*i*</sub> at random and compute
*R*<sub>*i*</sub> = *r*<sub>*i*</sub> ⋅ *G*. Let
*t*<sub>*i*</sub> ← *H*<sub>2</sub>(*R*<sub>*i*</sub>). Send
*t*<sub>*i*</sub> to all other signers corresponding to
*Y*<sub>1</sub>, ..., *Y*<sub>*n*</sub> and wait to receive
*t*<sub>*j*</sub> = *H*<sub>2</sub>(*R*<sub>*i*</sub>) from all other
signers *j* ≠ *i*.  

*Round 2:* Send *R*<sub>*i*</sub> to all other signers corresponding to
*Y*<sub>*i*</sub>, ..., *Y*<sub>*n*</sub> and wait to receive
*R*<sub>*j*</sub> from all other signers *j* ≠ *i*. Check that
*t*<sub>*j*</sub> = *H*<sub>2</sub>(*R*<sub>*j*</sub>) for all
*j* = 1, ..., *n*.  

*Round 3:* each party:  

1.  Compute *a**p**k* - Key Aggregation with public keys
    *Y*<sub>*i*</sub>, ..*Y*<sub>*n*</sub>.

2.  Compute
    *a*<sub>*i*</sub> = *H*<sub>1</sub>(*Y*<sub>*i*</sub>, {*Y*<sub>1</sub>, ..., *Y*<sub>*n*</sub>}).

3.  Compute *R̂* ← <img align="middle" src="https://latex.codecogs.com/gif.latex?%5Cprod_%7Bj%3D1%7D%5E%7Bn%7D"/>*R*<sub>*j*</sub>      and
    *c* ← *H*<sub>0</sub>(*R̂*, *a**p**k*, *m*).

4.  Compute
    *s*<sub>*i*</sub> ← *r*<sub>*i*</sub> + *c* ⋅ *x*<sub>*i*</sub> ⋅ *a*<sub>*i*</sub>mod *q*.

5.  Send *s*<sub>*i*</sub> to all other signers and wait to receive
    *s*<sub>*j*</sub> from other signers *j* ≠ *i*.

6.  Compute  *s* ← <img align="middle" src="https://latex.codecogs.com/gif.latex?%24%5Csum_%7Bj%3D1%7D%5E%7Bn%7D"/>*s*<sub>*j*</sub> and output
    (*R̂*, *s*) as the final signature

Validation is the same as in simple Schnorr (eq. 1).  
Conventions and preferred encodings of points and scalars can be found
in https://github.com/sipa/bips/blob/bip-schnorr/bip-schnorr.mediawiki.


Compact Multi-Signatures for Smaller Blockchains,
https://eprint.iacr.org/2018/483.pdf. Visited June 6th 2018.

Simple Schnorr Multi-Signatures with Applications to Bitcoin,
https://eprint.iacr.org/2018/068.pdf. Visited July 7th 2018.

https://github.com/sipa/bips/blob/bip-schnorr/bip-schnorr.mediawiki