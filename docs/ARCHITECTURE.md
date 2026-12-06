# Arquitetura técnica

**Estado:** proposta inicial — sujeita à especificação V1.

## 1. Objetivo

Separar a transformação matemática, a extração de características de mercado, a avaliação de condições, a geração de eventos e a apresentação visual. Esta separação permite testar o núcleo sem depender da plataforma gráfica.

## 2. Camadas propostas

1. **Entrada de dados:** recebe séries e metadados do mercado. A origem, granularidade, sessão e regras de inicialização ainda serão formalizadas.
2. **Núcleo matemático:** implementa operações módulo 9, raiz digital e verificações aritméticas com testes independentes.
3. **Extração de características:** converte dados de mercado em variáveis explicitamente definidas. Não deve misturar cálculo matemático com interpretação.
4. **Motor de condições:** combina as condições previstas na especificação combined. Pesos, limiares e precedências permanecem em aberto.
5. **Gestão de eventos:** classifica estados, evita duplicações e define quando um evento nasce, persiste ou termina.
6. **Apresentação:** expõe estados e sinais no gráfico sem alterar os cálculos centrais.
7. **Validação:** reproduz cálculos, mede falsos positivos e avalia resultados fora da amostra.

## 3. Fluxo lógico

Dados → normalização → núcleo matemático → características → avaliação combined → evento/estado → visualização.

## 4. Princípios de engenharia

- Determinismo: a mesma entrada e configuração devem produzir a mesma saída.
- Rastreabilidade: cada sinal deve poder ser explicado pelas condições que o produziram.
- Separação de responsabilidades.
- Ausência de look-ahead bias.
- Tratamento explícito de dados ausentes, inválidos e limites numéricos.
- Testes independentes da plataforma de execução.

## 5. Decisões ainda necessárias

- Definição formal de combined.
- Instrumentos, sessões e periodicidade de cálculo.
- Unidade de preço e tratamento de tick size.
- Regras de estado e confirmação de reversão.
- Contrato de entrada/saída do motor.
- Restrições e compatibilidade da implementação NTSL.

Nenhuma destas decisões deve ser presumida como já implementada.
