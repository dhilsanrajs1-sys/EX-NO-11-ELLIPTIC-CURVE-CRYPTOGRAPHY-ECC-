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
#include <stdio.h>
#include <string.h>

typedef long long ll;

/* Elliptic curve  y^2 = x^3 + ax + b  (mod p) */
const ll P = 751, A = -1, B = 188;
typedef struct { ll x, y; int inf; } Point;       /* inf = 1 means point at infinity */

Point G = {0, 376, 0};                            /* base point */

ll mod(ll v) { return ((v % P) + P) % P; }

ll modInverse(ll v) {                             /* extended Euclidean algorithm */
    ll t = 0, nt = 1, r = P, nr = mod(v);
    while (nr != 0) {
        ll q = r / nr, tmp;
        tmp = t - q * nt;  t = nt;  nt = tmp;
        tmp = r - q * nr;  r = nr;  nr = tmp;
    }
    return mod(t);
}

int onCurve(Point q) {
    if (q.inf) return 1;
    return mod(q.y * q.y) == mod(q.x * q.x % P * q.x + A * q.x + B);
}

/* Point addition / doubling on the curve */
Point add(Point p1, Point p2) {
    Point r = {0, 0, 1};
    if (p1.inf) return p2;
    if (p2.inf) return p1;
    if (p1.x == p2.x && mod(p1.y + p2.y) == 0) return r;   /* P + (-P) = infinity */

    ll s;
    if (p1.x == p2.x && p1.y == p2.y)                      /* doubling: s = (3x^2 + a) / 2y */
        s = mod(3 * p1.x % P * p1.x + A) * modInverse(2 * p1.y) % P;
    else                                                   /* addition: s = (y2-y1) / (x2-x1) */
        s = mod(p2.y - p1.y) * modInverse(p2.x - p1.x) % P;

    r.x = mod(s * s - p1.x - p2.x);
    r.y = mod(s * (p1.x - r.x) - p1.y);
    r.inf = 0;
    return r;
}

/* Scalar multiplication k x Pt using double-and-add */
Point multiply(ll k, Point pt) {
    Point result = {0, 0, 1};
    while (k > 0) {
        if (k & 1) result = add(result, pt);
        pt = add(pt, pt);
        k >>= 1;
    }
    return result;
}

/* Key stream byte derived from the shared secret point */
int keyByte(Point s, int i) { return (int)((s.x + i * s.y) % 256); }

int main() {
    char msg[100];
    ll d, k;
    int len;
    unsigned char cipher[100];

    printf("Curve: y^2 = x^3 + (%lld)x + %lld (mod %lld), base point G = (%lld, %lld)\n\n",
           A, B, P, G.x, G.y);

    /* Key generation: private key d, public key Q = d x G */
    printf("Enter the private key d (1-726): ");
    scanf("%lld", &d);
    printf("Enter the random number k (1-726): ");
    scanf("%lld", &k);
    getchar();
    printf("Enter the message: ");
    fgets(msg, sizeof(msg), stdin);
    msg[strcspn(msg, "\n")] = '\0';
    len = strlen(msg);

    Point Q = multiply(d, G);
    if (Q.inf || !onCurve(G)) { printf("Invalid private key.\n"); return 1; }
    printf("\nPublic key  Q = d x G : (%lld, %lld)\n", Q.x, Q.y);

    /* Encryption: C1 = k x G, shared secret S = k x Q, cipher = message XOR key stream */
    Point C1 = multiply(k, G);
    Point S1 = multiply(k, Q);
    if (C1.inf || S1.inf) { printf("Choose a different k.\n"); return 1; }
    printf("C1 = k x G            : (%lld, %lld)\n", C1.x, C1.y);

    printf("Encrypted message     : ");
    for (int i = 0; i < len; i++) {
        cipher[i] = (unsigned char)msg[i] ^ keyByte(S1, i);
        printf("%02X ", cipher[i]);
    }

    /* Decryption: S = d x C1 (equals k x Q), then XOR again */
    Point S2 = multiply(d, C1);
    printf("\nDecrypted message     : ");
    for (int i = 0; i < len; i++)
        printf("%c", cipher[i] ^ keyByte(S2, i));
    printf("\n");
    return 0;
}

## Output:
<img width="716" height="456" alt="image" src="https://github.com/user-attachments/assets/7917b105-6c53-4ecb-902b-2530aa293778" />


## Result:
The program is executed successfully

