Simple Schnorr Signature
========================

In this section we describe a multiparty Schnorr signature scheme for
elliptic curves based on the work of Boneh et al. section 5.1. The same
protocol can be found also in the MuSig paper.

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
<img src="https://latex.codecogs.com/gif.latex?%24%7Bapk%20%5Cleftarrow%20%5Cprod_%7Bi%3D1%7D%5E%7Bn%7D%20H_1%28Y_i%2C%5C%7BY_1%2C...%2CY_n%5C%7D%29%5Ccdot%20Y_i%20%7D%24"/>

**Signing:** Signing is an interactive three round protocol :  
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