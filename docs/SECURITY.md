# Segurança e criptografia

**Estado:** política inicial. Não existe algoritmo criptográfico próprio do NINE CHECK nesta fase.

## 1. Separação de conceitos

- MIT é a licença do software; não é criptografia.
- HTTPS/TLS protege dados em trânsito entre cliente e GitHub.
- SSH é um método de autenticação/transporte Git cuja segurança depende da chave e da configuração.
- A proteção dos dados armazenados na infraestrutura GitHub é responsabilidade da plataforma e dos seus controlos.

## 2. Requisitos do projeto

- Nunca guardar tokens, passwords, chaves privadas ou credenciais no repositório.
- Utilizar GitHub Secrets para credenciais necessárias a automações.
- Preferir tokens com privilégio mínimo e validade limitada.
- Ativar autenticação multifator na conta GitHub.
- Rever dependências e permissões de Actions antes de introduzir workflows.
- Não implementar criptografia própria.
- Se futuramente houver dados sensíveis locais, definir modelo de ameaça, gestão de chaves, algoritmo e ciclo de vida antes de implementar proteção criptográfica.

## 3. Integridade

- Usar commits rastreáveis.
- Rever alterações antes de publicar.
- Manter testes para validar integridade funcional e matemática.
- Não confundir assinatura de commit com encriptação.

## 4. Dados de mercado

Não incluir dados licenciados, credenciais de fornecedores ou dados pessoais sem autorização e enquadramento adequado.
