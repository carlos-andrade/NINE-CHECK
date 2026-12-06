# Fundamentação matemática

**Estado:** enquadramento inicial; formalização e testes pendentes.

## 1. Aritmética módulo 9

A prova dos nove explora propriedades de congruência módulo 9. Para um inteiro escrito em base decimal, a soma dos seus algarismos é congruente ao número original módulo 9.

Se (n = \sum_{i=0}^{k} a_i 10^i), então, como (10 \equiv 1 \pmod 9), temos:

\[
n \equiv \sum_{i=0}^{k} a_i \pmod 9.
\]

A raiz digital, com convenções próprias para zero e múltiplos de nove, representa o resíduo módulo 9 em forma decimal de 1 a 9.

## 2. Limites da propriedade

- A congruência preserva informação modular, não a magnitude nem a ordem completa dos números.
- Valores distintos podem ter a mesma raiz digital.
- A propriedade não contém, por si só, informação causal ou preditiva sobre preços.
- Uma coincidência numérica não constitui evidência de reversão.

## 3. Questões de formalização

- Como representar preços decimais sem erros de ponto flutuante?
- A transformação será aplicada a preços em ticks, variações, volumes ou outras grandezas?
- Como tratar valores negativos, zero, escalas e instrumentos com tick size diferente?
- Qual é a invariância desejada perante mudança de escala ou unidade?
- Como impedir que a transformação perca informação relevante por colisões de resíduos?

## 4. Testes matemáticos obrigatórios

- Congruência entre inteiro e soma dos algarismos.
- Raiz digital para zero, positivos e negativos, segundo convenção explicitada.
- Múltiplos de nove e valores adjacentes.
- Números grandes e limites de representação.
- Conversão de preço para unidades inteiras/ticks.
- Propriedades de repetibilidade e ausência de overflow.

## 5. Critério

A matemática deve ser validada independentemente dos dados de mercado. A utilidade como variável de um indicador é uma hipótese separada e exige validação empírica.
