# Projeto: Sistema de Gerenciamento de Tickets

Este repositório contém a aplicação de backend para um **Sistema de Gerenciamento de Tickets**. O sistema foi desenvolvido em Java com o framework Spring Boot e segue os princípios da Arquitetura Limpa.

---

## 1. Visão Geral da Arquitetura

O projeto foi desenhado como um monolito, com a responsabilidade dividida em três camadas principais:

- **Controlador (Controller):** Lida com as requisições HTTP e roteamento.
- **Serviço (Service):** Contém a lógica de negócio da aplicação.
- **Repositório (Repository):** Gerencia a persistência de dados no banco de dados.

### Diagrama C4 da Arquitetura

Aqui está um diagrama de alto nível da arquitetura do sistema:

![Diagrama da arquitetura](docs/diagrama_tickets.png)

*(A imagem acima é gerada automaticamente pelo fluxo de trabalho do GitHub Actions.)*

---

## 2. Como Rodar a Aplicação

Siga estes passos para rodar a aplicação localmente:

1.  **Pré-requisitos:** Certifique-se de ter o [JDK 21](https://www.oracle.com/java/technologies/downloads/) e o [Maven](https://maven.apache.org/download.cgi) instalados.
2.  **Clone o Repositório:**
    ```bash
    git clone [https://github.com/seu-usuario/ticketsystem.git](https://github.com/seu-usuario/ticketsystem.git)
    cd ticketsystem
    ```
3.  **Rode a Aplicação:**
    ```bash
    mvn spring-boot:run
    ```

---

## 3. Endpoints da API

A API expõe os seguintes endpoints REST para gerenciar tickets. Você pode acessá-los através da documentação do Swagger.

| Método | URL | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/tickets/` | Retorna todos os tickets |
| `POST` | `/api/tickets/` | Cria um novo ticket |
| `GET` | `/api/tickets/{id}` | Busca um ticket por ID |
| `PUT` | `/api/tickets/{id}` | Atualiza um ticket existente |
| `DELETE` | `/api/tickets/{id}` | Deleta um ticket por ID |