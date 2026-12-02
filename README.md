# BeatAPI - Gerenciamento de Playlist de Músicas

API RESTful e interface web para gerenciamento de playlists musicais, permitindo realizar operações completas de cadastro, consulta, edição e exclusão de músicas.

---

## Sobre o Projeto

O **BeatAPI** é uma aplicação full-stack desenvolvida para fins acadêmicos que integra um back-end estruturado em **C# (.NET)** com uma interface web leve em **JavaScript puro**. O objetivo principal é aplicar conceitos de desenvolvimento de APIs REST, persistência de dados relacional com ORM e consumo de serviços assíncronos no front-end.

### Funcionalidades
- **Listar músicas (`GET`):** Visualização completa das faixas cadastradas na playlist.
- **Adicionar música (`POST`):** Cadastro de novos registros na base de dados.
- **Atualizar música (`PUT`):** Edição das informações de músicas já existentes.
- **Remover música (`DELETE`):** Exclusão de registros da playlist.

---

## Tecnologias Utilizadas

### Back-end (`API`)
- **Linguagem:** C#
- **Framework:** .NET
- **ORM:** Entity Framework Core
- **Banco de Dados:** SQLite

### Front-end (`UI`)
- **Estrutura e Estilo:** HTML5, CSS3
- **Lógica e Consumo de API:** JavaScript (Fetch API)

---

## Estrutura do Repositório

```text
BeatAPI/
├── API/          # Código-fonte do back-end (.NET, Controllers, Models, DbContext)
├── UI/           # Arquivos do front-end (HTML, CSS e scripts JS)
└── README.md     # Documentação do projeto
```

---

## Como Executar o Projeto

### Pré-requisitos
- [.NET SDK](https://microsoft.com) instalado na máquina.
- Navegador web atualizado (ou extensão *Live Server* no VS Code).

### 1. Executando a API (Back-end)
1. Clone o repositório:
   ```bash
   git clone https://github.com
   ```
2. Acesse a pasta da API:
   ```bash
   cd BeatAPI/API
   ```
3. Restaure as dependências e execute a aplicação:
   ```bash
   dotnet restore
   dotnet run
   ```
4. A API estará disponível no endereço exibido no terminal (geralmente `http://localhost:5000` ou `https://localhost:7000`, com documentação Swagger em `/swagger`).

### 2. Executando a Interface (Front-end)
1. Navegue até a pasta `UI`:
   ```bash
   cd ../UI
   ```
2. Abra o arquivo `index.html` diretamente no navegador ou inicie através de um servidor local (como o *Live Server*).
3. Certifique-se de que a URL base nas requisições JavaScript aponta para a mesma porta em que a API está rodando.

---

## Créditos Acadêmicos

Projeto desenvolvido como atividade acadêmica sob orientação docente:

- **Alunos:** Bruno Viotto, Gabriela Pedroso, Michelle Bornes
- **Professor:** Gustavo Abreu
