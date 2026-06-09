# Álgebra de Destinos Fixos

**Unificação da Convergência Matricial, Permutações e Pesos Arbitrários**

**Autor:** L. Henrique Pereira Cardoso  
**Ano:** 2026  
**DOI:** [10.5281/zenodo.20601552](https://doi.org/10.5281/zenodo.20601552)

---

## Resumo

Este trabalho estende a formalização matricial da convergência de produtos
parciais (Cardoso, 2026) a um quadro unificado denominado **Álgebra de Destinos Fixos**.
Demonstramos que a multiplicação inteira, a soma de permutações digitais e o produto
ponderado por pesos arbitrários são instâncias de um único operador de convolução
posicional C[d, w], parametrizado por um vetor de dígitos d e um vetor de pesos w.

A estrutura de destinos fixos — central no trabalho anterior — permanece invariante
em todas as instâncias: apenas o perfil de colisões por posição varia. Em particular,
mostramos que o perfil triangular da multiplicação e o perfil plano das permutações
são relacionados por um operador de espelhamento E, e que o fatorial (n-1)! do
algoritmo de permutações é o fator de normalização desse nivelamento, não uma fórmula
combinatória independente.

Por fim, estendemos o operador para expoentes negativos (k ∈ ℤ), demonstrando que
a série telescópica dos inversos posicionais é o espelho fracionário do repetidor
inteiro, e que a condição de representação finita é governada por um critério de
inclusão de primos — o **Guardião dos Primos**.

---

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `algebra_destinos_fixos.tex` | Documento principal em LaTeX |
| `Referencias.tex` | Bibliografia |

---

## Como citar

```
L. H. Pereira Cardoso, "Álgebra de Destinos Fixos: Unificação da Convergência
Matricial, Permutações e Pesos Arbitrários," 2026.
DOI: 10.5281/zenodo.20601552
```

---

## Licenças

- **Documento** (`.tex`, PDF): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Código Python** (implementações incluídas no documento): [MIT License](https://opensource.org/licenses/MIT)

### MIT License (código)

Copyright (c) 2026 L. Henrique Pereira Cardoso

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files, to deal in the Software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the
Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions: The above copyright notice and this
permission notice shall be included in all copies or substantial portions of
the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
