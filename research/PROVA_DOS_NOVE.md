# Pesquisa — Prova dos nove

## Objetivo

Estudar a prova dos nove como técnica de verificação aritmética e avaliar, sem pressupor eficácia, se as propriedades de congruência módulo 9 podem fornecer uma transformação útil em dados de mercado.

## Fundamento

No sistema decimal, 10 é congruente a 1 módulo 9. Assim, um inteiro e a soma dos seus algarismos têm o mesmo resíduo módulo 9.

## Limitação central

A transformação é muitos-para-um: diferentes números podem produzir o mesmo resíduo. Portanto, não preserva toda a informação do valor original e não implica qualquer comportamento futuro do preço.

## Perguntas de pesquisa

1. Qual variável de mercado será transformada?
2. A transformação deve ser aplicada a valores absolutos ou diferenças?
3. Qual a influência da escala e do tick size?
4. O resíduo acrescenta informação em comparação com a variável original?
5. O resultado é robusto em diferentes instrumentos e períodos?

## Resultado esperado

Uma decisão fundamentada sobre manter, modificar ou abandonar a hipótese. A hipótese deve poder ser rejeitada pelos testes.
