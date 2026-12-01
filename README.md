## Cálculo Numérico

Repositório com as atividades da disciplina de **Cálculo Numérico**, feitas em **Python** em notebooks do Google Colab.

**Autor:** Letícia Yumi Matsune 

## Índice

| # | Atividade | Tema | Notebook |
|---|-----------|------|----------|
| 1 | ATV1 | Erros numéricos: truncamento, arredondamento, cancelamento e precisão | [`ATV1_CN.ipynb`](ATV1_CN.ipynb) |
| 2 | ATV2 | Estabilidade numérica e overflow (difusão de velocidade) | [`ATV2.ipynb`](ATV2.ipynb) |
| 3 | Atividade 3 | Zeros de funções: bisseção, Newton e secante | [`Atividade_3_Calculo_Numerico.ipynb`](Atividade_3_Calculo_Numerico.ipynb) |
| 4 | Interpolação | Erros em métodos de interpolação (Lagrange e splines) | [`Atv Interpolação.ipynb`](Atv%20Interpola%C3%A7%C3%A3o.ipynb) |
| 5 | Polinômio de Lagrange | Interpolação polinomial guiada | [`Atv_Polinômio_de_lagrange.ipynb`](Atv_Polin%C3%B4mio_de_lagrange.ipynb) |
| 6 | Eliminação de Gauss | Animação 3D da eliminação de Gauss | [`Eliminação_de_Gauss.ipynb`](Elimina%C3%A7%C3%A3o_de_Gauss.ipynb) |
| 7 | Gauss-Seidel | Método iterativo para sistemas lineares | [`atv_gauss_seidel.ipynb`](atv_gauss_seidel.ipynb) |

Material de apoio: [`Python - Manual Breve.pdf`](Python%20-%20Manual%20Breve.pdf) e [`Minha Literatura Matemática`](Minha%20Literatura%20Matem%C3%A1tica).

---

## 1. ATV1 — Erros numéricos

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/ATV1_CN.ipynb)

O notebook começa com a divisão de tarefas, define funções auxiliares (`truncar`, erro absoluto, relativo e percentual) e mostra primeiro que o mesmo desvio de +1 pesa de formas bem diferentes em `x = 100`, `10` e `0,1`.

**Parte A — Truncamento e arredondamento.** Aproxima `3,14159265`, `98,76543` e `0,00498765` com 0 a 4 casas decimais. Calcula os três erros para cada caso, monta a tabela e plota o erro absoluto em escala logarítmica. Conclusão: o arredondamento gera erro menor ou igual ao do truncamento.

**Parte B — Pressão arterial.** Usa 10 medições (entre 119,8 e 122,4 mmHg) e compara a série original com as versões arredondada e truncada para inteiros. Calcula média, mínimo, máximo, amplitude e desvio-padrão amostral, com gráficos e histogramas.

| Série | Média | Desvio-padrão |
|---|---|---|
| Original | 121,12 | 0,834 |
| Arredondada | 121,10 | 0,876 |
| Truncada | 120,70 | — |

Conclusão: a representação inteira preserva bem média e variabilidade (erro percentual da média abaixo de 0,5% no pior caso).

**Parte C — Vazão em tubo pequeno.** Aplica a equação de **Hagen–Poiseuille**, `Q = π·r⁴·Δp / (8·μ·L)`, com r = 0,80 mm, L = 0,20 m, μ = 3,5·10⁻³ Pa·s e Δp = 1200 Pa. Resultado: **Q ≈ 16,545 mL/min**.
- Arredondar ou truncar μ muda a vazão em 12,5% e 16,7%. Arredondar r e Δp não muda nada, pois seus valores já são "redondos".
- Varia o raio de 0,70 a 0,90 mm e mostra que o erro no raio é amplificado na vazão por causa do expoente 4.

**Parte D — Escoamento em um nanocateter.** Usa r = 50 nm, L = 10 µm e Δp = 5000 Pa, o que dá Q ≈ 3,51·10⁻¹⁹ m³/s.
- Estuda o erro geométrico para Δr de 0,1 a 5 nm e compara com a aproximação linear `4·Δr/r`. O erro exato chega a cerca de 46% e a aproximação linear subestima.
- Compara `float32` e `float64` (ε da máquina e diferença relativa da ordem de 10⁻⁷).
- Analisa a perda de significância por cancelamento ao comparar a subtração direta com a fórmula algébrica. O erro cresce a partir de Δr/r ≈ 10⁻¹¹.
- Explica o fenômeno físico: em escalas menores a razão superfície/volume aumenta e os efeitos viscosos e de parede ganham peso. Precisão numérica não é o mesmo que validade do modelo.

**Parte E — Síntese visual.** Gera um GIF do nanocateter: a seção transversal muda com o raio (45 → 55 nm, 60 quadros), com o valor da vazão e o erro em tempo real, enquanto a curva Q × r é construída ao lado.

---

## 2. ATV2 — Estabilidade e overflow

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/ATV2.ipynb)

Simula a **difusão de velocidade** de um fluido entre duas placas (H = 0,01 m, ν = 10⁻⁴ m²/s), com esquema explícito de diferenças finitas. A placa em `y = 0` se move a 1 m/s e o fluido começa parado. O critério de estabilidade é `r = ν·Δt/Δy² ≤ 1/2`.

| Situação | Δy (m) | Δt (s) | r | Resultado |
|---|---:|---:|---:|---|
| 21 pontos, caso A | 0,0005 | 0,001 | 0,4 | Estável |
| 21 pontos, caso B | 0,0005 | 0,002 | 0,8 | Instável, com overflow |
| 41 pontos | 0,00025 | 0,001 | 1,6 | Instável, com overflow |
| 41 pontos | 0,00025 | 0,00025 | 0,4 | Estável |

O que o notebook mostra:
- O caso instável estoura em `float32` no passo **121** e em `float64` no passo **917**. Trocar o tipo numérico só **adia** o overflow, e a correção real é respeitar `Δt ≤ Δy²/(2ν)`.
- Fisicamente, a velocidade deveria ficar entre 0 e 1 m/s. Valores muito maiores já indicam solução errada, mesmo antes do overflow.
- Refinar a malha exige reduzir também o passo de tempo.
- No caso estável (41 pontos, 10 000 passos, 2,5 s), o perfil final coincide com a solução estacionária `U(1 − y/H)`, com erro máximo de ≈ 1,2·10⁻¹¹ m/s.

---

## 3. Atividade 3 — Zeros de funções

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/Atividade_3_Calculo_Numerico.ipynb)

Implementa três métodos de busca de raízes (tolerância 10⁻⁶, máximo de 100 iterações) e aplica a quatro funções:

- `f1(x) = x² − 2`
- `f2(x) = x³ − x − 2`
- `f3(x) = e⁻ˣ − x`
- `f4(x) = x³ − 2x + 2`

| Função | Raiz aproximada | Bisseção | Newton | Secante |
|---|---:|---:|---:|---:|
| f1 | 1,41421 | 20 it. | 3 it. | 5 it. |
| f2 | 1,52138 | 20 it. | 2 it. | 6 it. |
| f3 | 0,56714 | 20 it. | 2 it. | 4 it. |
| f4 | −1,76929 | 20 it. | 4 it. | 6 it. |

Todos os métodos convergiram. A bisseção sempre precisou de 20 iterações, enquanto Newton e secante convergiram em bem menos.

O notebook também traz os gráficos das quatro funções e **três animações em GIF**: bisseção em f1 (intervalo encolhendo), Newton em f2 (retas tangentes) e secante em f3 (retas secantes). O link do relatório no Mathcha está no início do notebook.

---

## 4. Interpolação — Erros em métodos de interpolação

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/Atv%20Interpola%C3%A7%C3%A3o.ipynb)

O problema é estimar a temperatura ao longo de uma barra de 6 m, `T(x) = 18 + 2,4·x/L + 2,5·sen(πx/L)`, a partir de leituras de sensores. Compara Lagrange global, spline linear, spline quadrática (implementada à mão) e spline cúbica natural, medindo erro máximo, MAE e RMSE.

- **Etapa 1 (7 sensores exatos):** Lagrange tem o menor erro (Emax ≈ 8,5·10⁻⁵ °C), seguido da spline cúbica, da quadrática e da linear (≈ 8,2·10⁻² °C). O perfil é uma função suave e analítica, o que favorece o polinômio global.
- **Etapa 2:** nós equiespaçados × Chebyshev-Lobatto com N = 5, 9, 13, 17. Chebyshev tem erro menor em todos os casos testados, mas o fenômeno de Runge não aparece aqui porque a função é muito suave.
- **Etapa 3 (N de 4 a 40):** o Lagrange equiespaçado atinge o melhor erro em N ≈ 15 e depois piora por instabilidade numérica. Chebyshev se mantém em ≈ 10⁻¹⁴, e a spline cúbica melhora de forma regular. Também compara tempos de construção e avaliação.
- **Etapa 4 (sensores ruidosos e extrapolação):** simulação de Monte Carlo com ruído σ de 0,05 a 0,2 °C. Com σ = 0,1 °C e N = 21, o Lagrange equiespaçado chega a ≈ 65 °C de erro, contra ≈ 0,09 °C da spline. Fora de [0, 6] m o polinômio global extrapola muito mal com dados ruidosos.

Conclusão central: **interpolar não é filtrar**. Não existe um único melhor método para qualquer N, e com ruído o ideal é um suavizamento (mínimos quadrados ou spline de suavização). O notebook fecha com respostas e discussão sobre bordas e limitações práticas.

---

## 5. Polinômio de Lagrange — Interpolação polinomial guiada

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/Atv_Polin%C3%B4mio_de_lagrange.ipynb)

Atividade guiada no formato "leia, execute e responda", com respostas do grupo ao longo do notebook. Objetivos: distinguir interpolação de extrapolação, construir e avaliar o polinômio interpolador, comparar representações e ver como a escolha dos nós afeta o resultado.

- **Exemplo com 4 pontos** `(−2, 9), (−1, 4), (0, 1), (1, 0)`: o polinômio obtido é, na prática, `x² − 2x + 1 = (x − 1)²`. O coeficiente de x³ (~10⁻¹⁶) é só resíduo de arredondamento.
- **Conferência nos nós** (diferenças da ordem de 10⁻¹⁵) e classificação de valores consultados como interpolação ou extrapolação.
- **Comparação de ferramentas:** o resultado foi conferido no GeoGebra e no WolframAlpha, e as duas deram o mesmo polinômio.
- **Conjunto de medições B:** alterar `y(2)` em +0,5 muda a estimativa em `x = 1,5` de 2,3125 para 2,59375, e a curva inteira muda, não só perto do ponto.
- **Fenômeno de Runge:** com a função `1/(1+25x²)` e 5, 9 e 15 nós equiespaçados, as oscilações nas bordas crescem com o número de nós.
- **Interpolação × regressão**, com tabela comparativa e uma síntese final do grupo.

---

## 6. Eliminação de Gauss — Animação

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/Elimina%C3%A7%C3%A3o_de_Gauss.ipynb)

Notebook que resolve um sistema 3×3 por **eliminação de Gauss com pivotamento parcial** (com opção de desligar o pivotamento) e gera um **GIF 3D** da eliminação. Cada equação é desenhada como um plano no espaço, e as operações entre linhas aparecem como os planos se movendo até a solução. A matriz aumentada é exibida a cada passo.

O sistema é:

```
 2x +  y −  z =   8
−3x −  y + 2z = −11
−2x +  y + 2z =  −3
```

A solução encontrada é **x = 2, y = 3, z = −1**, com a conferência `A·x − b = 0`. O passo a passo é impresso (troca de linhas, multiplicadores, matriz a cada operação) e o GIF resultante tem 86 quadros.

---

## 7. Gauss-Seidel — Método iterativo

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LeticiaMatsune/cn/blob/main/atv_gauss_seidel.ipynb)

Resolve, pelo método de **Gauss-Seidel**, o sistema

```
10x −  y + 2z =   6
 −x + 11y −  z =  22
 2x −  y + 10z = −10
```

com chute inicial `(0, 0, 0)`, tolerância 10⁻⁵ e critério de parada pela norma do infinito de `x⁽ᵏ⁾ − x⁽ᵏ⁻¹⁾`. O notebook responde às questões 5 a 7 do roteiro:

- **Questão 5:** implementação e solução. Converge em **6 iterações** para `x = 1`, `y = 2`, `z = −1`.
- **Questão 6:** tabela com a aproximação e o erro de cada iteração. O erro cai de 2,05 (k = 1) para 1,26·10⁻⁶ (k = 6).
- **Questão 7:** gráficos da evolução de x, y e z e do erro em escala logarítmica, com a linha da tolerância.

---

## Material de apoio

- **`Python - Manual Breve.pdf`**: resumo dos comandos básicos de Python (entrada e saída, conversão de tipos, funções como `sum`, `max`, `round`, condicionais, laços, funções e operadores).
- **`Minha Literatura Matemática`**: texto sobre o livro *A Culpa é das Estrelas* (John Green), que usa o **Paradoxo de Zenão** (Aquiles e a tartaruga) e os **infinitos de Cantor**. Explica que uma soma infinita pode ser finita, como `1/2 + 1/4 + 1/8 + … = 1`, e que há infinitos de tamanhos diferentes.

## Como executar

1. Abra o notebook desejado pelo botão "Abrir no Colab".
2. Execute as células em ordem (*Ambiente de execução → Executar tudo*).

Bibliotecas usadas: `numpy`, `pandas`, `matplotlib`, `scipy` e `imageio` (para gerar GIFs). Todas já vêm instaladas no Colab.
