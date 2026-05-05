# Elgamal
**Theory:**
The ElGamal encryption algorithm is an asymmetric key cryptographic technique proposed by Taher ElGamal in 1985. It is based on modular exponentiation and the Discrete Logarithm Problem. It operates over a multiplicative group of integers modulo a large prime number.

---

**Procedure:**

**Selection of Public Parameters**
● Choose a large prime number ( p )
● Select a generator ( g ) such that ( g < p )
● These values are public

**Private Key Generation**
● Choose a private key ( x ), where ( 1 < x < p - 1 )
● Keep ( x ) secret

**Public Key Computation**
● Compute:
[
y = g^x \mod p
]
● Public key is ( (p, g, y) )

**Encryption Process**
● Choose message ( m ), where ( m < p )
● Select a random integer ( k )
● Compute:
[
c_1 = g^k \mod p
]
[
c_2 = m \cdot y^k \mod p
]
● Ciphertext is ( (c_1, c_2) )

**Decryption Process**
● Compute:
[
s = c_1^x \mod p
]
● Compute modular inverse of ( s )
● Recover message:
[
m = c_2 \cdot s^{-1} \mod p
]

**Verification**
● Compare decrypted message with original message
● If both are equal, the process is successful

#Elliptic Curve

**Theory:**
Elliptic Curve Cryptography (ECC) is an asymmetric key cryptographic technique based on the algebraic structure of elliptic curves over finite fields. Its security relies on the Elliptic Curve Discrete Logarithm Problem. ECC provides equivalent security with smaller key sizes compared to traditional methods.

---

**Procedure:**

**Selection of Public Parameters**
● Choose a prime number ( p )
● Define an elliptic curve:
[
y^2 = x^3 + ax + b \mod p
]
● Ensure:
[
4a^3 + 27b^2 \not\equiv 0 \mod p
]
● Select a base point ( G ) on the curve
● These values ( (p, a, b, G) ) are public

**Private Key Generation**
● Choose a private key ( d ), where ( 1 < d < n )
● Keep ( d ) secret

**Public Key Computation**
● Compute:
[
Q = d \cdot G
]
● Public key is ( (Q) )

**Encryption Process (ECC ElGamal)**
● Represent message ( M ) as a point on the curve
● Choose a random integer ( k )
● Compute:
[
C_1 = k \cdot G
]
[
C_2 = M + k \cdot Q
]
● Ciphertext is ( (C_1, C_2) )

**Decryption Process**
● Compute:
[
d \cdot C_1 = k \cdot Q
]
● Recover message:
[
M = C_2 - d \cdot C_1
]

**Verification**
● Compare decrypted point with original message point
● If both are equal, the process is successful

