# 🍪 Biscoiteria UP
 
Site de pedidos da Biscoiteria UP. O cliente descreve o que deseja (ocasião, data, orçamento, inspirações) e o pedido é montado automaticamente e enviado por WhatsApp para a biscoiteria. O projeto também inclui login e cadastro de clientes (CRUD).
 
> 🚧 **Projeto em desenvolvimento.** Última atualização: 24/11/2026
 
---
 
## 📊 Status do projeto
 
### Visão geral
 
| Etapa | Situação |
|---|---|
| Estrutura de pastas e repositório | 🟡 Em andamento |
| Páginas do site | 🔴 A fazer |
| Back-end (PHP + MySQL) | 🟡 Em andamento |
| Formulário → WhatsApp | 🔴 A fazer |
| Testes e ajustes finais | 🔴 A fazer |
 
Legenda: 🟢 Concluído · 🟡 Em andamento · 🔴 A fazer
 
### Checklist
 
**Base do projeto**
- [x] Repositório criado no GitHub
- [x] Estrutura de pastas completa
- [x] Arquivos organizados dentro das pastas
- [x] `.gitignore` configurado
- [ ] `database/database.sql` criado
- [ ] `config.example.php` criado
**Páginas**
- [ ] Home (`index.html`)
- [ ] Pagamento
- [ ] Login
- [ ] Contatos
**Back-end**
- [ ] Conexão com o banco de dados
- [ ] Cadastro de clientes (Create)
- [ ] Listagem de clientes (Read)
- [ ] Edição de clientes (Update)
- [ ] Exclusão de clientes (Delete)
- [ ] Login com sessão
- [ ] Logout
**Pedidos**
- [ ] Formulário de pedido (descrição, data da ocasião, orçamento, inspirações)
- [ ] Montagem automática da mensagem
- [ ] Envio do pedido ao WhatsApp da biscoiteria
**Finalização**
- [ ] Responsividade (celular e desktop)
- [ ] Validações de formulário
- [ ] Testes completos
- [ ] Prints adicionados ao README
- [ ] Revisão final do passo a passo de instalação
### Histórico de atualizações
 
| Data | O que mudou |
|---|---|
| 24/11/2026 | Estrutura inicial do repositório e do README |
| 06/12/2026 | Estrutura inicial das pastas e organização de arquivos |
 
---
 
## 🛠️ Tecnologias
 
- HTML5
- CSS3
- JavaScript (fetch, sem frameworks)
- PHP
- MySQL
## 📄 Páginas
 
| Página | Descrição |
|---|---|
| Home | Apresentação da biscoiteria e acesso ao pedido |
| Pagamento | Informações de pagamento |
| Login | Acesso de clientes a suas compras passadas |
| Contatos | Contatos e redes da biscoiteria |
 
## 📁 Estrutura de pastas
 
```
biscoiteria-up/
├── docs/                  # documentação, diagramas, requisitos
├── database/
│   └── database.sql       # criação das tabelas
├── src/
│   ├── index.html         # Home
│   └── assets/
│   │   ├── js/            # fetch, validações, mensagem do WhatsApp
│   │   └── php/           # conexão, login, CRUD de clientes
│   └── pages/
│       ├── css/
│       └── images/
├── .gitignore
├── LICENSE
└── README.md
```
 
## ▶️ Como rodar localmente
 
1. Instale o [XAMPP](https://www.apachefriends.org/) (ou outro servidor com PHP e MySQL).
2. Clone o repositório dentro da pasta `htdocs`:
```bash
git clone https://github.com/Luup2177/biscoiteria-up.git
```
3. Abra o phpMyAdmin e importe o arquivo `database/database.sql`.
4. Copie `config.example.php` para `config.php` (em `src/assets/php/`) e preencha host, usuário, senha e nome do banco.
5. Inicie o Apache e o MySQL no XAMPP.
6. Acesse `http://localhost/biscoiteria-up/src/`.
> ⚠️ O arquivo `config.php` não vai para o GitHub. Ele está no `.gitignore`.
 
## 🔄 Trabalhando em mais de uma máquina
 
```bash
git pull          # ao começar
# ...trabalha...
git add .
git commit -m "feat: descrição do que foi feito"
git push          # ao terminar
```
 
## ✍️ Padrão de commits
 
- `feat:` nova funcionalidade
- `fix:` correção de erro
- `docs:` documentação
- `style:` ajustes de CSS
- `refactor:` reorganização sem mudar o comportamento
## 👤 Autor
 
**Luigi Ulbrich Pietrobon**
GitHub: [@Luup2177](https://github.com/Luup2177)
 
