# NINE CHECK

Projeto de pesquisa e desenvolvimento de um indicador experimental para análise de possíveis reversões de mercado, tendo a prova dos nove como fundamento matemático a investigar.

> **Estado:** organização inicial e especificação em elaboração. Não existe, nesta revisão, implementação operacional validada.

## Direção definida

- **Finalidade:** reversal (investigação de possíveis reversões).
- **Ambiente:** combined (arquitetura destinada a combinar componentes/condições, ainda por especificar formalmente).
- **Plataforma-alvo considerada:** Profit / NTSL, a confirmar na especificação técnica.
- **Princípio:** matemática primeiro; implementação depois; validação antes de qualquer alegação de desempenho.

## O que é a prova dos nove neste projeto

A prova dos nove será estudada como transformação/verificação aritmética baseada em congruências módulo 9 e raiz digital. Ela não demonstra, isoladamente, que o preço irá reverter. A hipótese de utilidade no mercado precisa ser formulada, testada e refutada ou sustentada por dados.

## Estrutura

- `docs/`: arquitetura, especificações, validação, segurança e roadmap.
- `research/`: fundamentos matemáticos e hipóteses de mercado.
- `src/`: futura implementação, separada por responsabilidade.
- `tests/`: testes matemáticos, funcionais e históricos.
- `platforms/profit/ntsl/`: futura integração com Profit/NTSL.
- `examples/`: exemplos reproduzíveis.

## Estado atual

A branch `main` contém a organização documental inicial. Os diretórios de código são pontos de organização, não indicam que exista código funcional.

## Governança

Consultar [CHANGELOG](CHANGELOG.md), [ROADMAP](docs/ROADMAP.md), [Arquitetura](docs/ARCHITECTURE.md) e [Segurança](docs/SECURITY.md). Alterações relevantes devem ser documentadas e testadas.

## Licença

Distribuído sob a licença MIT. Ver [LICENSE](LICENSE).
