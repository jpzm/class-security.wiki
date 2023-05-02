# Introduction

Proteção de informação e de canais de comunicação é um dos fundamentos de segurança da informação.
O domínio da criptologia, definida como o estudo da criptografia e da criptoanálise, é necessário para que um profissional da área entenda o que pode ser protegido e o quão robusta é a proteção utilizada.
A criptografia é prática e o estudo de técnicas para comunicação segura em um ambiente passível de presença de adversários (entidade maliciosa cujo objetivo é impedir a segurança).
Analisar aspectos de sistemas criptográficos quanto sua robustez à ataques é papel da criptoanálise.
Especificamente, é uma informação importante sobre o sistema analisado o conhecimento do esforço computacional necessário para violá-lo.

# Cryptography

```mermaid
flowchart LR
    subgraph sender [Sender: S]
        A[Data: D]
    end
    sender --> channel;
    subgraph channel [Channel: C]
        C[Data: D]
    end
    channel --> receiver;
    subgraph receiver [Receiver: R]
        E[Data: D]
    end
```

$$E=F_e(D,K)$$

$$D=F_d(E,K)$$

## Fundamentals


### CIA Triad

1. [data confidentiality](https://en.wikipedia.org/wiki/Data_confidentiality),
1. [data integrity](https://en.wikipedia.org/wiki/Data_integrity), and
1. [data availability](https://en.wikipedia.org/wiki/Data_availability)

### Security Properties

1. Confidentiality
2. Integrity
3. Availability
4. Authenticity
5. Non-repudiation

### Classic Ciphers

1. **substituição**: ; e
1. **transposição**: .

#### Substitution Cipher

|  1  |  2  |  3  |  4  | ... |  23 |  24 |  25 |  26 |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| `a` | `b` | `c` | `d` | ... | `w` | `x` | `y` | `z` |
| `c` | `d` | `e` | `f` | ... | `y` | `z` | `a` | `b` |

> **NOTA** - Mais sobre cifras baseadas em substituição em [Substitution cipher](https://en.wikipedia.org/wiki/Substitution_cipher).

#### Transposition Cipher

Por exemplo, a mensagem `This is an original message!` com a chave `4165273` é organizada da seguinte forma.

|  4  |  1  |  6  |  5  |  2  |  7  |  3  |
|-----|-----|-----|-----|-----|-----|-----|
| `T` | `h` | `i` | `s` | ` ` | `i` | `s` |
| ` ` | `a` | `n` | ` ` | `o` | `r` | `i` |
| `g` | `i` | `n` | `a` | `l` | ` ` | `m` |
| `e` | `s` | `s` | `a` | `g` | `e` | `!` |

Ordenando as colunas em relação a chave tem-se o seguinte resultado.

|  1  |  2  |  3  |  4  |  5  |  6  |  7  |
|-----|-----|-----|-----|-----|-----|-----|
| `h` | ` ` | `s` | `T` | `s` | `i` | `i` |
| `a` | `o` | `i` | ` ` | ` ` | `n` | `r` |
| `i` | `l` | `m` | `g` | `a` | `n` | ` ` |
| `s` | `g` | `!` | `e` | `a` | `s` | `e` |

Dessa forma, a mensagem a ser transmitida pode ser organizada por linhas ou por colunas.

| `4165273` | `This is an original message!` |
|-----------|--------------------------------|
|    linhas | `h sTsiiaoi  nrilmgan sg!ease` |
|   colunas | `hais olgsim!T ges aainnsir e` |

> **NOTA** - Mais sobre cifras baseadas em transposição em [Transposition cipher](https://en.wikipedia.org/wiki/Transposition_cipher).

## Symmetric Encryption

```mermaid
flowchart LR
    style Y fill:#ffaaaa
    style X fill:#ffaaaa
    subgraph sender [Sender: S]
        direction TB
        A[Data: D] --> B
        B{{"E = Fe(D, K)"}}
        B --- Y[R.Key: K]
    end
    sender --> channel
    subgraph channel [Channel: C]
        C[Encrypted Data: E]
    end
    channel --> receiver
    subgraph receiver [Receiver: R]
        direction TB
        X[R.Key: K] --- D
        D{{"D = Fd(E, K)"}} --> E
        E[Data: D]
    end
```

$$F_e(D, K:(k,n)) = \lbrace \forall x \in D \mid y = (x + k)\mod n \rbrace$$

$$F_d(E, K:(k,n)) = \lbrace \forall y \in E \mid x = (y - k)\mod n \rbrace$$

## Asymmetric Encryption

```mermaid
flowchart LR
    style Y fill:#aaffaa
    style X fill:#ffaaaa
    subgraph sender [Sender: S]
        direction TB
        A[Data: D] --> B
        B{{"E = Fe(D, Ke)"}}
        B --- Y[R.Public: Ke]
    end
    sender --> channel
    subgraph channel [Channel: C]
        C[Encrypted Data: E]
    end
    channel --> receiver
    subgraph receiver [Receiver: R]
        direction TB
        X[R.Private: Kd] --- D
        D{{"D = Fd(E, Kd)"}} --> E
        E[Data: D]
    end
```

1. Escolher dois números primos $p$ e $q$;
1. Calcular $n=pq$;
1. Calcular $\lambda(n)=\text{lcm}(p-1,q-1)$ ([Carmichael's totient function](https://en.wikipedia.org/wiki/Carmichael%27s_totient_function));
1. Escolher um inteiro $e$ tal que $0 \lt e \lt \lambda(n)$ e $\text{gcd}(e,\lambda(n))=1$; e
1. Determinar $d$ tal que $de \equiv 1 \mod \lambda(n)$.

$$F_e(D, K_e:(e,n)) = \lbrace \forall x \in D \mid y = x^{e}\mod n \rbrace$$

$$F_d(E, K_d:(d,n)) = \lbrace \forall y \in E \mid x = y^{d}\mod n \rbrace$$


# Cryptanalysis
