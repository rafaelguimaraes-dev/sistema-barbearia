# Sistema de Gestão de Barbearia

Sistema em Java para gerenciar a rotina de uma barbearia, com interface de menu no terminal. Foi desenvolvido como trabalho acadêmico na UFVJM.

## Funcionalidades

- Cadastro de **clientes, funcionários, serviços e produtos**
- **Agendamentos**, com fila de espera e controle de status
- **Ordens de serviço** e estações de atendimento
- **Controle de ponto** dos funcionários
- **Financeiro**: vendas, notas fiscais, despesas e relatórios
- Controle de **estoque**
- **Login** de usuários
- Buscas de agendamentos por data e por funcionário

## Destaques técnicos

- **Orientação a objetos**: herança entre entidades (`Pessoa` → `Cliente` e `Funcionario`) e enums para status e tipos
- **Gerenciador genérico** (`GerenciadorGenerico`) reaproveitado por todos os módulos
- **Persistência em JSON** com Gson, incluindo um adapter para `LocalDateTime`
- Padrão de projeto **Interpreter** nas buscas de agendamentos
- **Comparators** para ordenar clientes e agendamentos

## Tecnologias

Java 24 · Maven · Gson

## Estrutura

```
src/main/java
├── agendamento/          # agendamentos e fila de espera
├── controller/           # gerenciadores de clientes, funcionários, produtos e serviços
├── controleponto/        # registro de ponto
├── entidades/            # Pessoa, Cliente, Funcionario, Produto, Servico
├── estacoesatendimento/  # estações de atendimento
├── financeiro/           # vendas, notas fiscais, despesas e relatórios
├── interpreter/          # buscas com o padrão Interpreter
├── login/                # autenticação
├── ordemdeservico/       # ordens de serviço
└── barbearia/            # classe principal com o menu
Json/                     # arquivos de dados
```

## Como rodar

Com Java 24 e Maven instalados, na pasta raiz do projeto:

```bash
mvn compile exec:java
```

Também dá para abrir o projeto em uma IDE (NetBeans, IntelliJ) e executar a classe `barbearia.Barbearia`.

## Equipe

- [@rafaelguimaraes-dev](https://github.com/rafaelguimaraes-dev)
- [@marcioajribeiro](https://github.com/marcioajribeiro)
