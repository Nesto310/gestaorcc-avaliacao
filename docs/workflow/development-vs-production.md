# Separação entre Desenvolvimento e Produção

Adotamos o **GitHub Flow** para manter a separação segura dos ambientes.

## Arquivos e Ambientes
* **Desenvolvimento:** Ocorrerá em branches separadas (ex: `feat/cadastro`). Arquivos sensíveis como `.env` e bancos `.sqlite3` locais ficarão isolados e não subirão para o repositório graças ao `.gitignore`.
* **Produção:** A branch `main` será a nossa versão de produção. Apenas código finalizado, revisado e o arquivo `requirements.txt` irão para esta branch.