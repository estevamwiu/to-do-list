# 📝 To-Do List - Just do it.

Um aplicativo simples e intuitivo de gerenciamento de tarefas, desenvolvido com Angular, Bulma e JSON Server, com o objetivo de ajudar o usuário a organizar suas atividades diárias de forma prática e eficiente.

---

## 🚀 Funcionalidades

- ➕ Adicionar novas tarefas
- 📋 Listar tarefas cadastradas
- ✅ Marcar tarefas como concluídas
- 🗂️ Página exclusiva para tarefas concluídas
- 🧭 Navegação entre páginas (Home, Concluídas, Sobre)
- 💾 Integração com JSON Server para simular persistência de dados
- 🎨 Interface moderna e responsiva com Bulma

---

## 🧠 Tecnologias utilizadas

- **Angular Framework** — principal para criação dos componentes e lógica da aplicação
- **TypeScript** — linguagem utilizada para tipagem e organização do código
- **HTML5 / CSS3** — estrutura e estilização da aplicação
- **Bulma CSS Framework** — framework CSS utilizado para o layout responsivo
- **JSON Server** — API fake utilizada para armazenar as tarefas

---

## ⚙️ Como executar o projeto

1️⃣ Clone o repositório:
```bash
git clone https://github.com/estevamwiu/to-do-list-angular.git
```

2️⃣ Instale as dependências:
```bash
cd to-do-list-angular
npm install
```

3️⃣ Inicie o servidor JSON (em outro terminal):
```bash
npx json-server --watch db.json --port 3000
```

4️⃣ Rode o projeto Angular:
```bash
ng serve
```

5️⃣ Acesse no navegador: [http://localhost:4200/](http://localhost:4200/)

---

## 📁 Estrutura do projeto

```
to-do-list-angular/
├── src/
│   ├── app/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── app.module.ts
│   ├── assets/
│   └── index.html
├── db.json
├── angular.json
├── package.json
└── README.md
```

---

## 🧩 Melhorias futuras

- 🔔 Sistema de notificação de tarefas pendentes
- 📅 Organização por data e prioridade
- 💡 Login e autenticação de usuários
- ☁️ Integração com backend real (Firebase ou Node.js)

---

## 📬 Contato

- GitHub: @estevamwiu
- LinkedIn: https://www.linkedin.com/in/estevamwiu/
- E-mail: williamestevam@outlook.com

## 📄 Licença

Este projeto está sob a licença MIT.

---

⭐ Se você gostou deste projeto, deixe uma estrela no repositório!
