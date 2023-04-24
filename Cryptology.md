# Introduction

Proteção de informação e de canais de comunicação é um dos fundamentos de segurança da informação.
O domínio da criptologia, definida como o estudo da criptografia e da criptoanálise, é necessário para que um profissional da área entenda o que pode ser protegido e o quão robusta é a proteção utilizada.
A criptografia é prática e o estudo de técnicas para comunicação segura em um ambiente passível de presença de adversários (entidade maliciosa cujo objetivo é impedir a segurança).
Analisar os aspectos de qualidade de sistemas criptográficos quanto sua robustez à ataques é papel da criptoanálise.
Especificamente, é uma informação importante sobre o sistema analisado o conhecimento do esforço computacional necessário para violar o sistema e ganhar acesso indevido à mensagem original.

# Information Theory

# Symmetric Encryption

```mermaid
flowchart LR
    subgraph Sender
        A[Data: D]
    end
    Sender --> Encryption
    subgraph Encryption
        B{{"C = f(D, K)"}}
    end
    Encryption --> Channel
    subgraph Channel
        C[Code: C]
    end
    Channel --> Decryption
    subgraph Decryption
        D{{"D = g(C, K)"}}
    end
    Decryption --> Receiver
    subgraph Receiver
        E[Data: D]
    end
```

# Asymmetric Encryption

# Time Complexity
