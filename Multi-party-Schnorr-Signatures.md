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