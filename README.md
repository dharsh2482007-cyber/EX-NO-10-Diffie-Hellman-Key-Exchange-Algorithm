# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:



#include <stdio.h>

int main()
{
    int p, g, a, b, x, y, ka, kb;

    printf("Name: PRIYADHARSHINI P \n");
    printf("Experiment: Diffie-Hellman Key Exchange\n\n");

    printf("Enter prime number p: ");
    scanf("%d", &p);

    printf("Enter primitive root g: ");
    scanf("%d", &g);

    printf("Enter private key of Alice: ");
    scanf("%d", &a);

    printf("Enter private key of Bob: ");
    scanf("%d", &b);

    x = 1;
    for(int i = 0; i < a; i++)
        x = (x * g) % p;

    y = 1;
    for(int i = 0; i < b; i++)
        y = (y * g) % p;

    ka = 1;
    for(int i = 0; i < a; i++)
        ka = (ka * y) % p;

    kb = 1;
    for(int i = 0; i < b; i++)
        kb = (kb * x) % p;

    printf("\nAlice's Public Key: %d", x);
    printf("\nBob's Public Key: %d", y);
    printf("\nAlice's Shared Secret Key: %d", ka);
    printf("\nBob's Shared Secret Key: %d\n", kb);

    if(ka == kb)
        printf("Key Exchange Successful");

    return 0;
}

## Output:

<img width="1662" height="652" alt="image" src="https://github.com/user-attachments/assets/bd7fd292-f566-4809-ad9c-feb1fa1c976d" />




## Result:

The Diffie-Hellman Key Exchange Algorithm was implemented and executed successfully. Both Alice and Bob generated the same shared secret key, demonstrating successful key exchange.
  The program is executed successfully

