# CarteiraDigital

Aplicação web de carteira digital: cadastro de usuários, depósito, saque e transferência entre contas, com histórico de transferências. O backend é uma API em ASP.NET Core (Minimal APIs) com SQLite, e o frontend em HTML, CSS e JavaScript puro é servido pela própria API.

## Funcionalidades

- Cadastro de usuários (todo usuário começa com saldo zero)
- Depósito e saque, com validação de valor e de saldo suficiente
- Transferência entre usuários, com validação de saldo e registro no histórico
- Histórico de transferências, com a mais recente primeiro
- Busca de usuários por nome ou ID
- A conta ativa fica salva no navegador (`localStorage`)
- Interface com cartão de saldo, abas de operação e notificações (toasts)

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Backend | C# · .NET 10 · ASP.NET Core Minimal APIs |
| Banco de dados | SQLite · Entity Framework Core |
| Frontend | HTML5 · CSS3 · JavaScript (vanilla) |
| Documentação da API | OpenAPI |

## Como executar

**Pré-requisito:** [.NET 10 SDK](https://dotnet.microsoft.com/download)

```bash
git clone https://github.com/SEU-USUARIO/CarteiraDigital.git
cd CarteiraDigital
dotnet run --project MinhaPrimeiraApi/MinhaPrimeiraApi.csproj
```

Depois abra **http://localhost:5016** no navegador.

O banco `carteira.db` é criado automaticamente na primeira execução, se ainda não existir. Não é preciso rodar migrations.

> O frontend usa o mesmo endereço da API, então ele precisa ser acessado pelo servidor. Abrir o `index.html` direto pelo explorador de arquivos não funciona.

## Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/usuarios` | Cadastra um usuário |
| `GET` | `/usuarios` | Lista os usuários e seus saldos |
| `POST` | `/carteira/deposito` | Deposita um valor na conta de um usuário |
| `POST` | `/carteira/saque` | Saca um valor, se houver saldo suficiente |
| `POST` | `/carteira/transferencia` | Transfere um valor entre dois usuários |
| `GET` | `/carteira/transferencias` | Lista o histórico de transferências |

### Exemplos de requisição

**Cadastrar usuário**
```json
POST /usuarios
{ "nome": "Maria Silva" }
```

**Depósito ou saque**
```json
POST /carteira/deposito
{ "usuarioId": 1, "valor": 150.00 }
```

**Transferência**
```json
POST /carteira/transferencia
{ "origemUsuarioId": 1, "destinoUsuarioId": 2, "valor": 50.00 }
```

### Respostas de erro

| Status | Quando acontece |
|---|---|
| `400 Bad Request` | Nome vazio, valor menor ou igual a zero, ou saldo insuficiente |
| `404 Not Found` | Usuário de origem ou destino não encontrado |

A especificação OpenAPI fica disponível em `/openapi/v1.json`.

## Estrutura do projeto

```
CarteiraDigital/
├── MinhaPrimeiraApi/
│   ├── Program.cs          # API, modelos e DbContext
│   ├── wwwroot/            # Frontend (index.html, style.css, app.js)
│   ├── carteira.db         # Banco SQLite
│   └── Properties/
│       └── launchSettings.json
├── MinhaPrimeiraApi.slnx
└── README.md
```

## Melhorias futuras

- Trocar `double` por `decimal` nos valores monetários, para evitar erros de arredondamento
- Autenticação e autorização (hoje qualquer cliente pode operar qualquer conta)
- Envolver a transferência em uma transação explícita
- Registrar também depósitos e saques no histórico
- Separar a API em camadas (serviços e repositórios) e adicionar testes automatizados
- Sanitizar os nomes de usuário antes de inserir no DOM
- Restringir a política de CORS, que hoje aceita qualquer origem
