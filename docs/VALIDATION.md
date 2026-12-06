# Plano de validação

**Estado:** plano inicial; resultados ainda inexistentes.

## 1. Validação matemática

Verificar propriedades módulo 9 e raiz digital com testes unitários, casos-limite e resultados de referência calculados independentemente.

## 2. Validação funcional

Testar entradas válidas e inválidas, estados, transições, repetibilidade, reinicialização de sessão e ausência de dependência de dados futuros.

## 3. Validação de mercado

Antes de testar, definir objetivamente o evento de reversão, horizonte, universo, período, granularidade e custos. Separar amostras de desenvolvimento, validação e teste final.

## 4. Métricas a considerar

- Precisão e taxa de falsos positivos.
- Recall/cobertura dos eventos definidos.
- Antecedência do alerta.
- Frequência de sinais.
- Desempenho por instrumento e regime.
- Sensibilidade a custos, slippage e parâmetros.
- Estabilidade fora da amostra.

## 5. Controles contra vieses

- Sem look-ahead bias.
- Sem survivorship bias quando aplicável.
- Sem otimização repetida sobre o conjunto de teste.
- Inclusão de custos realistas.
- Registo de todas as versões e parâmetros.
- Comparação com baseline simples.

## 6. Estado dos resultados

Nenhum resultado de backtest ou validação de eficácia está documentado nesta versão.
