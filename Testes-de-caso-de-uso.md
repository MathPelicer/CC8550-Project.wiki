# 1 - Testes de Caso de Uso

Para cada caso de uso existentes e documentados no projeto, há um documento que trate de todos os testes e que assegure que todos os requisitos tenham sido implementados corretamente. Para cada caso de uso são criadas as Tabelas de cenário, Tabelas de decisão e Roteiros de teste para o detalhamento.

## 1.1 - E1 Adicionar Aluno

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

|                    | Cenário 01                   | Cenário 02                                      | Cenário 03                                            |
| :----------------- | :--------------------------- | :---------------------------------------------- | :---------------------------------------------------- |
| Nome               | Válido                       | Válido                                          | Válido                                                |
| Registro CBJ       | Válido                       | Válido                                          | Válido                                                |
| CPF                | Válido                       | Inválido                                        | Válido                                                |
| E-mail             | Válido                       | Válido                                          | Válido                                                |
| Data de Nascimento | Válido                       | Válido                                          | Não preenchido                                        |
| RG                 | Válido                       | Válido                                          | Válido                                                |
| Fone 1             | Válido                       | Válido                                          | Válido                                                |
| Fone 2             | Válido                       | Válido                                          | Válido                                                |
| Endereço           | Válido                       | Válido                                          | Válido                                                |
| Professor          | Válido                       | Válido                                          | Válido                                                |
| Entidade           | Válido                       | Válido                                          | Válido                                                |
| Resultado          | Aluno cadastrado com sucesso | Erro: Informa dados inválidos e requer correção | Erro: Informa dados não preenchidos e requer inserção |


### Roteiro de teste

Deve haver pelo menos 1 professor e 1 entidade cadastradas previamente no sistema

Professor:
- Sérgio Pírez
- Registro CBJ = 11

Entidade:
- HeadBull

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção de cadastro de alunos.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = 10
> - Preencher "CPF" = 234.587.246-22
> - Preencher "E-mail" = [pierre_gaslindo@gmail.com](mailto:pierre_gaslindo@gmail.com)
> - Preencher "Data de Nascimento" = 15/12/2022
> - Preencher "RG" = 58.357.798-X
> - Preencher "Órgão Expedidor" = SSP
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 09112-280
> - Selecionar "Professor" = Sérgio Pírez
> - Selecionar "Entidade" = HeadBull

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção de cadastro de alunos.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = 10
> - Preencher "CPF" = 123.123.123-12
> - Preencher "E-mail" = [pierre_gaslindo@gmail.com](mailto:pierre_gaslindo@gmail.com)
> - Preencher "Data de Nascimento" = 15/12/2022
> - Preencher "RG" = 58.357.798-X
> - Preencher "Órgão Expedidor" = SSP
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 09112-280
> - Selecionar "Professor" = Sérgio Pírez
> - Selecionar "Entidade" = HeadBull

5. Verificar mensagem de erro do sistema para informação inválida e pedido de correção.

#### **Cenário 3**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção de cadastro de alunos.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = 10
> - Preencher "CPF" = 123.123.123-12
> - Preencher "E-mail" = [pierre_gaslindo@gmail.com](mailto:pierre_gaslindo@gmail.com)
> - Preencher "Data de Nascimento" = 
> - Preencher "RG" = 58.357.798-X
> - Preencher "Órgão Expedidor" = SSP
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 09112-280
> - Selecionar "Professor" = Sérgio Pírez
> - Selecionar "Entidade" = HeadBull

5. Verificar mensagem de erro do sistema para informação não preenchida e pedido de correção.

## 1.2 - E2 Atualizar Aluno

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

|              | Cenário 01       | Cenário 02       | Cenário 03                  | Cenário 04                |
| :----------- | :--------------- | :--------------- | :-------------------------- | :------------------------ |
| Nome         | Válido           | Válido           | Válido                      | Não preenchido            |
| Registro CBJ | Válido           | Inválido         | Não preenchido              | Válido                    |
| Resultado    | Aluno atualizado | Aluno atualizado | Erro: Informações inválidas | Erro: Dados não inseridos |

### Roteiro de teste

Deve haver pelo menos um aluno cadastrado previamente

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de alunos.
4. Ao acessar o formulário de atualização dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = 19
5. Verificar mensagem de sucesso para atualização de aluno

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de alunos.
4. Ao acessar o formulário de atualização dos alunos:
> - Verificar se todos os campos estão vazios
> - Selecionar opção "Buscar aluno"
> - - Preencher "Registro CBJ" = 19
> - - Verificar se os campos estão vazios
> - - Digitar Nome = "Pierre Gaslindo"
> - - Verificar se o aluno foi encontrado
> - - Selecionar aluno encontrado
> - Após o formulário de atualização abrir:
> - Digitar Nome = "Pierre Gaslindo"
> - Selecionar opção "Atualizar Dados"
5. Verificar mensagem de sucesso para atualização de aluno

#### **Cenário 3**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de alunos.
4. Ao acessar o formulário de atualização dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = 1010
5. Verificar mensagem de erro de dados inválidos

#### **Cenário 4**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de alunos.
4. Ao acessar o formulário de atualização dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = ""
> - Preencher "Registro CBJ" = 10
5. Verificar mensagem de erro de dados não preenchidos

## 1.3 - E3 Deletar Aluno

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

### Roteiro de teste

## 1.4 - E4 Buscar Aluno

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

|              | Cenário 01       | Cenário 02                 |
| :----------- | :--------------- | :------------------------- |
| Nome         | Válido           | Válido                     |
| Registro CBJ | Válido           | Não preenchido             |
| Resultado    | Aluno encontrado | Erro: Aluno não encontrado |

### Roteiro de teste

Deve haver pelo menos um aluno cadastrado previamente

Aluno:
- Nome = Pierre Gaslindo
- Registro CBJ = 10

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de Busca de alunos.
4. Ao acessar o formulário de busca dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = 10
5. Verificar mensagem de sucesso para busca de aluno

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de Busca de alunos.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Pierre Gaslindo"
> - Preencher "Registro CBJ" = ""
5. Verificar mensagem de aluno não encontrado.

## 1.5 - E5 Adicionar Professor

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos     |
| --------- | --------------- | ----------------------- |
| Cenário 1 | Fluxo Principal |                         |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.4.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 7.a   |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 7.b   |

### Tabela de decisão

|                                   | Cenário 01           | Cenário 02           | Cenário 03                    | Cenário 04                          |
| :-------------------------------- | :------------------- | :------------------- | :---------------------------- | :---------------------------------- |
| Professor tem registro como Aluno | Sim                  | Não                  | Não                           | Não                                 |
| Nome                              | Válido               | Válido               | Válido                        | Válido                              |
| Registro CBJ                      | Válido               | Válido               | Válido                        | Válido                              |
| CPF                               | Válido               | Inválido             | Inválido                      | Válido                              |
| E-mail                            | Válido               | Válido               | Válido                        | Válido                              |
| Data de Nascimento                | Válido               | Válido               | Válido                        | Não preenchido                      |
| RG                                | Válido               | Válido               | Válido                        | Válido                              |
| Fone 1                            | Válido               | Válido               | Válido                        | Válido                              |
| Fone 2                            | Válido               | Válido               | Válido                        | Válido                              |
| Endereço                          | Válido               | Válido               | Válido                        | Válido                              |
| Professor                         | Válido               | Válido               | Válido                        | Válido                              |
| Entidade                          | Válido               | Válido               | Válido                        | Válido                              |
| Resultado                         | Professor cadastrado | Professor cadastrado | Erro: Informa dados inválidos | Erro: Informa dados não preenchidos |

### Roteiro de teste

Deve haver pelo menos um aluno e uma entidade cadastrado previamente

Aluno:
- Nome = "Sebastião Vettel"
- Registro CBJ = "5"

Entidade:
- Nome: "Stroll Martin"

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção "Cadastrar professor".
4. Ao acessar o formulário de cadastro de professor:
> - Verificar exibição de pergunta se o novo professor já tem cadastro
> - Selecionar opção "sim"
> - Selecionar opção "buscar aluno"
> - - Com formuário de busca de aluno aberto:
> - - Verificar se os campos estão vazios
> - - Digitar Nome = "Sebastião Vettel"
> - - Verificar se o aluno foi encontrado
> - - Selecionar aluno encontrado
> - Após o formulário de cadastro de professor abrir:
> - Verificar se campos estão preenchidos com as informações do aluno procurado e selecionado
> - Selecionar entidade "Stroll Martin"
> - Finalizar cadastro
5. Verificar mensagem de sucesso para cadastro do professor.

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção de cadastro de professor.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar exibição de pergunta se o novo professor já tem cadastro
> - Selecionar opção "não"
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Sebastião Vettel"
> - Preencher "Registro CBJ" = 5
> - Preencher "CPF" = 587.246.235-76
> - Preencher "E-mail" = [sebatiao_vettel@gmail.com](mailto:sebatiao_vettel@gmail.com)
> - Preencher "Data de Nascimento" = 13/05/1980
> - Preencher "RG" = 58.357.798-X
> - Preencher "Órgão Expedidor" = SSP
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 09112-280
> - Selecionar "Entidade" = "Stroll Martin"
5. Verificar mensagem de sucesso para cadastro de professor.

#### **Cenário 3**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção de cadastro de professor.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar exibição de pergunta se o novo professor já tem cadastro
> - Selecionar opção "não"
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Sebastião Vettel"
> - Preencher "Registro CBJ" = 5
> - Preencher "CPF" = 123.123.123-12
> - Preencher "E-mail" = [sebatiao_vettel@gmail.com](mailto:sebatiao_vettel@gmail.com)
> - Preencher "Data de Nascimento" = 13/05/1980
> - Preencher "RG" = 58.357.798-X
> - Preencher "Órgão Expedidor" = SSP
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 09112-280
> - Selecionar "Entidade" = "Stroll Martin"
5. Verificar mensagem de erro para dados inválidos.

#### **Cenário 4**

1. Garantir que o sistema está na tela inicial.
2. Garantir que aluno e entidade foram cadastrados no sistema previamente e corretamente
3. Selecionar a opção de cadastro de professor.
4. Ao acessar o formulário de cadastros dos alunos:
> - Verificar exibição de pergunta se o novo professor já tem cadastro
> - Selecionar opção "não"
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Sebastião Vettel"
> - Preencher "Registro CBJ" = 5
> - Preencher "CPF" = 587.246.235-76
> - Preencher "E-mail" = [sebatiao_vettel@gmail.com](mailto:sebatiao_vettel@gmail.com)
> - Preencher "Data de Nascimento" = ""
> - Preencher "RG" = 58.357.798-X
> - Preencher "Órgão Expedidor" = SSP
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 09112-280
> - Selecionar "Entidade" = "Stroll Martin"
1. Verificar mensagem de erro para dados não preenchidos.

## 1.6 - E6 Atualizar Professor

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

|              | Cenário 01           | Cenário 02           | Cenário 03                  | Cenário 04                |
| :----------- | :------------------- | :------------------- | :-------------------------- | :------------------------ |
| Nome         | Válido               | Válido               | Válido                      | Não preenchido            |
| Registro CBJ | Válido               | Inválido             | Não preenchido              | Válido                    |
| Resultado    | Professor atualizado | Professor atualizado | Erro: Informações inválidas | Erro: Dados não inseridos |

### Roteiro de teste

Deve haver pelo menos um professor cadastrado previamente

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de professores.
4. Ao acessar o formulário de atualização dos professores:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Sebastião Vettel"
> - Preencher "Registro CBJ" = 1
5. Verificar mensagem de sucesso para atualização de professor

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de professores.
4. Ao acessar o formulário de atualização dos professores:
> - Verificar se todos os campos estão vazios
> - Selecionar opção "Buscar professor"
> - - Verificar se os campos estão vazios
> - - Digitar Nome = "Sebastião Vettel"
> - - Verificar se o professor foi encontrado
> - - Selecionar professor encontrado
> - Após o formulário de atualização abrir:
> - Digitar Nome = "Tião Vettel"
> - Selecionar opção "Atualizar Dados"
1. Verificar mensagem de sucesso para atualização de professor

#### **Cenário 3**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de professores.
4. Ao acessar o formulário de atualização dos professores:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Sebastião Vettel"
> - Preencher "Registro CBJ" = 5are
5. Verificar mensagem de erro de dados inválidos

#### **Cenário 4**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de professores.
4. Ao acessar o formulário de atualização dos professores:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = ""
> - Preencher "Registro CBJ" = 5
5. Verificar mensagem de erro de dados não preenchidos

## 1.7 - E7 Deletar Professor

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

### Roteiro de teste

## 1.8 - E8 Buscar Professor

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

|              | Cenário 01       | Cenário 02                 |
| :----------- | :--------------- | :------------------------- |
| Nome         | Válido           | Válido                     |
| Registro CBJ | Válido           | Não preenchido             |
| Resultado    | Aluno encontrado | Erro: Aluno não encontrado |

### Roteiro de teste

Deve haver pelo menos um aluno cadastrado previamente

Professor:
- Nome = Sebastião Vettel
- Registro CBJ = 5

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de Busca de professores.
4. Ao acessar o formulário de busca dos professores:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Sebastião Vettel"
> - Preencher "Registro CBJ" = ""
5. Verificar mensagem de sucesso para busca de professor

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que professor foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de Busca de professores.
4. Ao acessar o formulário de cadastros dos professores:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "Tião Vettel"
> - Preencher "Registro CBJ" = ""
5. Verificar mensagem de professor não encontrado.

## 1.9 - E9 Adicionar Entidade

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 5.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 5.b |

### Tabela de decisão

|           | Cenário 01           | Cenário 02                    | Cenário 03                          |
| :-------- | :------------------- | :---------------------------- | :---------------------------------- |
| Nome      | Válido               | Válido                        | Válido                              |
| CNPJ      | Válido               | Inválido                      | Não preenchido                      |
| Fone 1    | Válido               | Válido                        | Válido                              |
| Fone 2    | Válido               | Válido                        | Válido                              |
| Endereço  | Válido               | Válido                        | Válido                              |
| Resultado | Professor cadastrado | Erro: Informa dados inválidos | Erro: Informa dados não preenchidos |

### Roteiro de teste

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Selecionar a opção "Cadastrar entidade".
3. Ao acessar o formulário de cadastro de entidade:
> - Verificar se os campos estão vazios
> - Preencher "Nome" = "McLata"
> - Preencher "Cnpj" = 73.836.149/0001-63
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 06434-543
1. Verificar mensagem de sucesso para cadastro do entidade.

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Selecionar a opção "Cadastrar entidade".
3. Ao acessar o formulário de cadastro de entidade:
> - Verificar se os campos estão vazios
> - Preencher "Nome" = "McLata"
> - Preencher "Cnpj" = 73.836.149/0001-63rtyesfgd
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 06434-543
4. Verificar mensagem de sucesso para cadastro do entidade.

#### **Cenário 3**

1. Garantir que o sistema está na tela inicial.
2. Selecionar a opção "Cadastrar entidade".
3. Ao acessar o formulário de cadastro de entidade:
> - Verificar se os campos estão vazios
> - Preencher "Nome" = "McLata"
> - Preencher "Cnpj" = ""
> - Preencher "Fone 1" = 11 998234674
> - Preencher "Fone 2" = 11 955776893
> - Preencher "Rua" = Rua Dona Escolástica
> - Preencher "Número" = 365
> - Preencher "Bairro" = Vila Matilde
> - Preencher "Cidade" = São Paulo
> - Preencher "Estado" = São Paulo
> - Preencher "CEP" = 06434-543
1. Verificar mensagem de sucesso para cadastro do entidade.

## 1.10 - E10 Atualizar Entidade

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

### Roteiro de teste

## 1.11 - E11 Deletar Entidade

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

|              | Cenário 01           | Cenário 02           | Cenário 03                  | Cenário 04                |
| :----------- | :------------------- | :------------------- | :-------------------------- | :------------------------ |
| Nome         | Válido               | Válido               | Válido                      | Não preenchido            |
| Registro CBJ | Válido               | Inválido             | Não preenchido              | Válido                    |
| Resultado    | Professor atualizado | Professor atualizado | Erro: Informações inválidas | Erro: Dados não inseridos |

### Roteiro de teste

Deve haver pelo menos uma entidade cadastrada previamente.

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que entidade foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de entidadees.
4. Ao acessar o formulário de atualização dos entidadees:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "McLata"
> - Preencher "CNPJ" = 73.836.149/0001-63
5. Verificar mensagem de sucesso para atualização de entidade

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que entidade foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de entidadees.
4. Ao acessar o formulário de atualização dos entidadees:
> - Verificar se todos os campos estão vazios
> - Selecionar opção "Buscar entidade"
> - - Verificar se os campos estão vazios
> - - Digitar Nome = "McLata"
> - - Verificar se o entidade foi encontrado
> - - Selecionar entidade encontrado
> - Após o formulário de atualização abrir:
> - Digitar Nome = "McLaren"
> - Selecionar opção "Atualizar Dados"
1. Verificar mensagem de sucesso para atualização de entidade

#### **Cenário 3**

1. Garantir que o sistema está na tela inicial.
2. Garantir que entidade foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de entidadees.
4. Ao acessar o formulário de atualização dos entidadees:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "McLata"
> - Preencher "CNPJ" = 73.83sa6.149/0001-63
5. Verificar mensagem de erro de dados inválidos

#### **Cenário 4**

1. Garantir que o sistema está na tela inicial.
2. Garantir que entidade foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de atualização de entidadees.
4. Ao acessar o formulário de atualização dos entidadees:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = ""
> - Preencher "CNPJ" = 73.836.149/0001-63
5. Verificar mensagem de erro de dados não preenchidos

## 1.12 - E12 Buscar Entidade

### Tabela de cenários de teste

| Cenários  | Fluxos          | Fluxos alternativos   |
| --------- | --------------- | --------------------- |
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

|           | Cenário 01       | Cenário 02                 |
| :-------- | :--------------- | :------------------------- |
| Nome      | Válido           | Válido                     |
| CNPJ      | Válido           | Não preenchido             |
| Resultado | Aluno encontrado | Erro: Aluno não encontrado |

### Roteiro de teste

Deve haver pelo menos uma entidade cadastrada previamente.

Entidade:
- Nome = McLata
- CNPJ = 73.836.149/0001-63

#### **Cenário 1**

1. Garantir que o sistema está na tela inicial.
2. Garantir que entidade foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de Busca de entidades.
4. Ao acessar o formulário de busca dos entidades:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "McLata"
> - Preencher "CNPJ" = ""
5. Verificar mensagem de sucesso para busca de entidade

#### **Cenário 2**

1. Garantir que o sistema está na tela inicial.
2. Garantir que entidade foi cadastrado no sistema previamente e corretamente
3. Selecionar a opção de Busca de entidades.
4. Ao acessar o formulário de cadastros dos entidades:
> - Verificar se todos os campos estão vazios
> - Preencher "Nome" = "McLaren"
> - Preencher "CNPJ" = ""
5. Verificar mensagem de entidade não encontrado.