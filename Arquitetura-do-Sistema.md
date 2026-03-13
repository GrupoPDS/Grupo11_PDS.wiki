# Arquitetura do Sistema

## Padrão Arquitetural

O sistema foi desenvolvido utilizando o padrão arquitetural MVC (Model–View–Controller), que organiza a aplicação em três camadas principais, separando a lógica de negócio da interface do usuário.

* **Model:** Responsável pela representação dos dados e pelas regras de negócio da aplicação.

* **View:** Responsável pela interface com o usuário, desenvolvida no frontend utilizando React.

* **Controller:** Responsável por receber as requisições do sistema, processá-las e interagir com o Model. Essa camada foi implementada no backend utilizando Spring Boot.

A utilização do padrão MVC facilita a organização do código, melhora a manutenção do sistema e permite uma separação clara de responsabilidades dentro da aplicação.

## Tecnologias

## Backend

* Java 17
* Spring Boot 3.2
* Maven

## Frontend

* React
* TypeScript
* Vite
* TailwindCSS

## Banco de Dados

* PostgreSQL 16


## Ferramentas de desenvolvimento

* Git
* GitHub
* Jira

## CI/CD

* GitHub Actions

## Documentação

* SpringDoc 
* OpenAPI (Swagger)

## Infra-estrutura

* Docker
* Docker Compose
* Nginx


## Utilização da Tecnologia

### Frontend

* Desenvolvido utilizando React + Vite

* Responsável pela interface gráfica do sistema

* Permite que usuários e bibliotecários interajam com as funcionalidades da aplicação

### Backend

* Desenvolvido utilizando Spring Boot

* Responsável pelas regras de negócio do sistema

* Disponibiliza uma API REST para comunicação com o frontend

### Infraestrutura

* Utilização de Docker para containerização dos serviços

* Docker Compose para orquestração da aplicação

* GitHub Actions para automação de processos de integração contínua

### Fluxo de funcionamento

Usuário → Frontend (React) → API Backend (Spring Boot) → Banco de Dados

