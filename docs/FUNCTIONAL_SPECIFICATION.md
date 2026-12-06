# Especificação funcional — V1

**Estado:** esqueleto de especificação. Não aprovado como regra operacional final.

## 1. Identidade

- Projeto: NINE CHECK.
- Versão de especificação: V1 (em elaboração).
- Finalidade escolhida: reversal.
- Ambiente escolhido: combined.

## 2. Objetivo funcional

Investigar se transformações aritméticas derivadas da prova dos nove, combinadas com condições de mercado definidas e mensuráveis, podem ajudar a identificar contextos compatíveis com possíveis reversões.

O sistema não deve afirmar que prevê ou garante reversões.

## 3. Entradas

Ainda por definir formalmente:
- instrumento e mercado;
- série de preços utilizada;
- granularidade temporal ou por negócio;
- sessão e limites de cada período;
- escala inteira/ticks;
- eventuais dados adicionais exigidos pelo modo combined.

## 4. Saídas previstas

A especificação deverá definir:
- estado neutro;
- condição candidata;
- condição confirmada, se existir confirmação;
- invalidação;
- dados de diagnóstico que expliquem a classificação.

Os nomes e a semântica finais dependem das regras aprovadas.

## 5. Requisitos não funcionais

- Cálculo determinístico.
- Sem utilização de dados futuros.
- Parâmetros explícitos e documentados.
- Separação entre cálculo e visualização.
- Testabilidade fora da plataforma.
- Desempenho compatível com a granularidade escolhida.

## 6. Critérios de aceitação da V1

A V1 só poderá ser considerada especificada quando:
1. todas as entradas tiverem tipo, unidade e regra de atualização;
2. cada transformação matemática tiver definição inequívoca;
3. combined estiver formalmente definido;
4. os estados e transições estiverem descritos;
5. existirem exemplos calculados manualmente;
6. os casos-limite e critérios de teste estiverem registados.

## 7. Fora do âmbito nesta fase

- Promessas de rentabilidade.
- Execução automática de ordens.
- Otimização de parâmetros com base no mesmo conjunto usado para avaliação.
- Declaração de eficácia sem validação independente.
