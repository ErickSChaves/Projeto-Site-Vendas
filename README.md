# Sistema Web de Vendas

Sistema web desenvolvido para gerenciamento de uma loja, com funcionalidades de cadastro e administração de clientes, produtos, categorias e vendas.

O projeto foi desenvolvido com PHP e MySQL, utilizando uma estrutura organizada para separar as responsabilidades da aplicação.

## Tecnologias utilizadas

- **PHP:** desenvolvimento da lógica de negócio e funcionalidades do sistema.
- **MySQL:** armazenamento e gerenciamento dos dados.
- **HTML5:** estruturação das páginas.
- **CSS3 / SCSS:** estilização e apresentação visual.
- **JavaScript:** funcionalidades e interações da interface.

## Funcionalidades

- Cadastro e gerenciamento de clientes.
- Cadastro e gerenciamento de produtos.
- Gerenciamento de categorias.
- Controle de informações relacionadas às vendas.
- Área interna para gerenciamento do sistema.
- Área externa para interação com a aplicação.
- Integração com banco de dados MySQL.

## Estrutura do projeto

O projeto está organizado em diretórios para facilitar a manutenção e a separação das responsabilidades:

| Diretório / Arquivo | Descrição |
|---|---|
| `AreaExterna/` | Páginas da área externa do sistema. |
| `AreaInterna/` | Páginas destinadas ao gerenciamento interno. |
| `Assets/` | Recursos utilizados na interface. |
| `Cadastros/` | Funcionalidades relacionadas aos cadastros. |
| `controller/` | Controle das operações e requisições. |
| `dao/` | Acesso e manipulação dos dados. |
| `model/` | Representação das entidades do sistema. |
| `js/` | Scripts JavaScript. |
| `scss/` | Arquivos de estilização. |
| `bdloja.sql` | Script SQL do banco de dados. |
| `global.php` | Configurações gerais da aplicação. |

## Organização e arquitetura

A aplicação utiliza conceitos do padrão MVC (Model-View-Controller), buscando separar a representação dos dados, as regras de negócio e a interface.

Também utiliza o padrão DAO (Data Access Object) para organizar as operações de acesso ao banco de dados.

## Como executar o projeto

1. Instale um ambiente de desenvolvimento PHP, como XAMPP.
2. Clone este repositório:

   ```bash
   git clone https://github.com/ErickSChaves/Projeto-Site-Vendas.git
   ```

3. Coloque o projeto no diretório de hospedagem local do seu ambiente PHP.
4. Inicie o Apache e o MySQL.
5. Acesse o phpMyAdmin e importe o arquivo `bdloja.sql`.
6. Configure as credenciais de conexão com o banco de dados no arquivo `global.php`.
7. Acesse a aplicação pelo navegador utilizando o endereço local correspondente à pasta do projeto.

## Objetivo do projeto

Este projeto foi desenvolvido com o objetivo de aplicar conhecimentos em desenvolvimento web, integração com banco de dados relacionais e organização de aplicações, trabalhando com funcionalidades comuns em sistemas comerciais.

---

**Desenvolvido por Erick Chaves**

[GitHub](https://github.com/ErickSChaves)
