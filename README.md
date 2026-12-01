# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)

## Name: DHILSANRAJ S
## Date: 01-12-26
## Reg.no: 212225230058

## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```.c

    printf("Enter the base point G (x and y): ");
    scanf("%lld %lld", &G.x, &G.y);
    G.infinity = 0;

    printf("Enter Alice's private key: ");
    scanf("%lld", &privateA);

    printf("Enter Bob's private key: ");
    scanf("%lld", &privateB);

    publicA = scalarMultiplication(G, privateA, a, p);
    publicB = scalarMultiplication(G, privateB, a, p);

    printf("Alice's public key: ");
    printPoint(publicA);

    printf("Bob's public key: ");
    printPoint(publicB);

    sharedA = scalarMultiplication(publicB, privateA, a, p);
    sharedB = scalarMultiplication(publicA, privateB, a, p);

    printf("Shared secret computed by Alice: ");
    printPoint(sharedA);

    printf("Shared secret computed by Bob: ");
    printPoint(sharedB);

    if (sharedA.infinity == sharedB.infinity &&
        (sharedA.infinity ||
        (sharedA.x == sharedB.x && sharedA.y == sharedB.y)))
        printf("Key exchange successful. Both shared secrets match!\n");
    else
        printf("Key exchange failed. Shared secrets do not match.\n");

    return 0;
}



```


## Output:

<img width="1917" height="883" alt="Screenshot 2026-12-01 142411" src="https://github.com/user-attachments/assets/48887aa1-5708-41be-9e90-09da21ae3070" />

## Result:
The program is executed successfully

