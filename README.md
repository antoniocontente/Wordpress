# WordPress CV — Ficha 6 (Engenharia de Software)

Aplicação multi-contentor com **WordPress**, **MySQL** e **phpMyAdmin** orquestrada com Docker Compose.

## Acesso à aplicação

- **WordPress (Site):** `http://localhost` (porta **80**)
- **Consola de Administração (`wp-admin`):** `http://localhost/wp-admin/`
  - **Utilizador:** `admin`
  - **Password:** `123456`
- **phpMyAdmin:** `http://localhost:8081/` (porta **8081**)

## Estrutura do repositório

- `docker-compose.yml` — definição dos serviços (`db`, `phpmyadmin`, `wordpress`), rede `back` e volumes.
- `db/backup.sql` — dump completo da base de dados `wordpress` (importado automaticamente na 1.ª execução).
- `wp-content/` — temas, plugins e uploads do WordPress.
- `README.md` — informação de acesso e execução.

## Como executar localmente

1. Criar um ficheiro `.env` na raiz com as variáveis:
   ```env
   MYSQL_ROOT_PASSWORD=antonio2
   MYSQL_USER=wp_user
   MYSQL_PASSWORD=wp_password
   ```
2. Iniciar os contentores:
   ```bash
   docker compose up -d
   ```
