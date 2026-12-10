# 🍪 Biscoiteria UP

Site de pedidos da Biscoiteria UP. O cliente descreve o que deseja (ocasião, data, orçamento, inspirações), o pedido é montado automaticamente, salvo no banco de dados e enviado por WhatsApp para a biscoiteria. O preparo só começa depois do pagamento. O projeto também inclui login e cadastro de clientes (CRUD).

> 🚧 **Projeto em desenvolvimento.** Última atualização: 06/12/2026

---

## 📊 Status do projeto

### Visão geral

| Etapa | Situação |
|---|---|
| Estrutura de pastas e repositório | 🟢 Concluído |
| Páginas do site | 🟡 Em andamento |
| Back-end (PHP + MySQL) |  🔴 A fazer |
| Pedidos (formulário, banco, WhatsApp, pagamento) | 🔴 A fazer |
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
- [ ] Especificações e diagrama de casos de uso adicionados em `docs/`

**Páginas**

- [x] Home (`index.html`)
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
- [ ] Perfis de acesso (Visitante, Cliente, Vendedora, Administrador)

**Pedidos**

- [ ] Formulário de pedido (descrição, data da ocasião, orçamento, inspirações)
- [ ] Seleção de inspirações
- [ ] Montagem automática da mensagem
- [ ] Salvar o pedido no banco de dados
- [ ] Envio do pedido ao WhatsApp da biscoiteria
- [ ] Pagamento do pedido (obrigatório antes do preparo)
- [ ] Status do pedido (aguardando pagamento, pago, em preparo)
- [ ] Consulta de pedidos anteriores pelo cliente logado

**Conteúdo do site**

- [x] Introdução "quem sou eu"
- [ ] Menu de preços
- [ ] Inspirações por categoria

**Painel da vendedora e do administrador**

- [ ] Receber e acompanhar pedidos
- [ ] Editar produtos, preços e contatos
- [ ] Conferir pagamentos
- [ ] Gerenciar clientes e vendedoras (administrador)

**Finalização**

- [x] Responsividade (celular, tablet e desktop)
- [ ] Validações de formulário
- [ ] Proteção contra SQL injection (prepared statements)
- [ ] Teste com 10 acessos simultâneos
- [ ] Testes completos
- [ ] Prints adicionados ao README
- [ ] Revisão final do passo a passo de instalação

### Histórico de atualizações

| Data | O que mudou |
|---|---|
| 24/11/2026 | Estrutura inicial do repositório e do README |
| 06/12/2026 | Estrutura inicial das pastas e organização de arquivos |
| 06/12/2026 | Requisitos, perfis de acesso, fluxo do pedido e diagrama de casos de uso documentados |
| 10/12/2026 | Estruturação básica CSS e HTML página Home e começo da criação das outras páginas |

---

## 🔄 Fluxo do pedido

1. O visitante navega pelos produtos e inspirações e monta o pedido (login é opcional).
2. O pedido é **salvo no banco de dados** e a mensagem automática é **enviada por WhatsApp** para a biscoiteria.
3. O cliente **realiza o pagamento**, que é validado.
4. **Só depois do pagamento** a vendedora inicia o preparo na cozinha.

## 👥 Perfis de acesso

| Perfil | O que pode fazer |
|---|---|
| Visitante | Ver produtos, inspirações e contatos; fazer pedido e pagar sem precisar de login |
| Cliente | Tudo do visitante, mais gerenciar o próprio cadastro e consultar pedidos anteriores |
| Vendedora | Receber pedidos, editar produtos, preços e contatos, conferir pagamentos |
| Administrador | Tudo da vendedora, mais gerenciar clientes, vendedoras e manter o site |

## 📋 Requisitos

**Funcionais**

- Mensagem automática do pedido enviada ao WhatsApp
- Seleção de inspirações
- Serviço personalizado
- Pagamento do pedido antes do início do preparo
- Pedidos salvos no banco de dados

**Não funcionais**

- Suportar 10 usuários simultâneos
- Sem acesso direto ao banco de dados pelo navegador
- Proteção contra SQL injection
- Layout responsivo (celular, tablet e PC)
- Resposta rápida (tempo de resposta a especificar)

## 📚 Documentação

- [Especificações](docs/especificacoes.pdf)
- [Diagrama de casos de uso](docs/diagrama-casos-de-uso.pdf)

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
| Pagamento | Informações e confirmação de pagamento do pedido |
| Login | Acesso de clientes a suas compras passadas (não obrigatório para pedir) |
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
│   │   └── php/           # conexão, login, CRUD de clientes, pedidos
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
