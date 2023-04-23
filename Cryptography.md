# Introduction

Proteção de informação e de canais de comunicação é um dos fundamentos de segurança da informação.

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
