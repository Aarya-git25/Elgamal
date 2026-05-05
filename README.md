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
