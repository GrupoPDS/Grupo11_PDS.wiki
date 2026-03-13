# Arquitetura do Sistema

O sistema foi desenvolvido utilizando uma arquitetura cliente-servidor, separando claramente a interface do usuário, as regras de negócio e a infraestrutura da aplicação.

## Componentes do sistema

### Frontend

Desenvolvido utilizando React + Vite

Responsável pela interface gráfica do sistema

Permite que usuários e bibliotecários interajam com as funcionalidades da aplicação

### Backend

Desenvolvido utilizando Spring Boot

Responsável pelas regras de negócio do sistema

Disponibiliza uma API REST para comunicação com o frontend

### Infraestrutura

Utilização de Docker para containerização dos serviços

Docker Compose para orquestração da aplicação

GitHub Actions para automação de processos de integração contínua

### Fluxo de funcionamento

Usuário → Frontend (React) → API Backend (Spring Boot) → Banco de Dados