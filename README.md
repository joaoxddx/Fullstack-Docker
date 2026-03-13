# 🚀 Ambiente Full Stack com Docker

Este projeto configura automaticamente um ambiente de desenvolvimento **Full Stack** utilizando **Docker Compose**.  
A arquitetura inclui frontend, backend, banco de dados, ferramenta de administração e proxy reverso.

## 📦 Tecnologias utilizadas

- Frontend: React + Vite
- Backend: NestJS
- Banco de dados: PostgreSQL
- Administração do banco: pgAdmin
- Proxy reverso: Nginx
- Orquestração de containers: Docker Compose

---

# ▶️ Como executar o projeto

Para iniciar todo o ambiente de desenvolvimento execute o seguinte comando na raiz do projeto:

```bash
docker-compose up --build -d
