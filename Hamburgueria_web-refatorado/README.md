🍔 Hamburgueria Web

Sistema web desenvolvido para gerenciamento de uma hamburgueria, permitindo o controle de pedidos, lanches, bebidas e estoque de forma eficiente.

O projeto foi criado com foco em organização de vendas, automação de processos, melhor controle de Estoque, maior Lucro sobre a empresa, Relatórios de Desempenho, Sistema de Análise,  e facilidade de uso para administradores do sistema.

📌 Funcionalidades

✅ Cadastro de lanches
✅ Cadastro de bebidas
✅ Controle de estoque
✅ Registro de vendas
✅ Sistema de login e autenticação
✅ Controle de acesso por usuário (admin)
✅ Listagem e edição de produtos
✅ Dashboard com informações de vendas e Desempenho dos Garçoms


🧑‍💻 Tecnologias Utilizadas
Python
Flask
HTML5
CSS3
Bootstrap
JavaScript
MySQL
Jinja2


## Como rodar

O web consome a [Hamburgueria API](https://github.com/vinicincosta/HamburgueriaAPI-refatorada-master-master) (que precisa estar no ar) e guarda o token do usuário na sessão. Só entram `admin` e `cozinha`.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
copy .env.example .env          # preencha SECRET_KEY e API_URL
python main.py                  # http://127.0.0.1:5001
```

### Docker (junto com a API)

1. Na pasta da API: `docker compose up -d` (cria a rede `hamburgueria`).
2. Aqui: `copy .env.example .env`, preencha `SECRET_KEY` e rode `docker compose up --build -d`.
3. Acesse `http://localhost:5001`. O web chama a API em `http://api:5000`.

## Quem vê o quê

| Tela | admin | cozinha |
|---|---|---|
| Pedidos, lanches, bebidas, receitas | sim | sim |
| Insumos, categorias, lanche x insumo (consulta) | sim | sim |
| Vendas, gráficos, funcionários, entradas | sim | não |
| Cadastros e edições | sim | não |

As permissões valem também na API: mesmo que alguém abra uma tela pela URL, a API devolve 403 se o papel não permitir.

