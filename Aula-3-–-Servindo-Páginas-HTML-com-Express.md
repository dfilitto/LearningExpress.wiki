# Aula 3 – Servindo Páginas HTML com Express

## 🎯 Objetivo

Nesta aula, você vai aprender como servir páginas HTML usando o Express.  
Vamos construir um pequeno site com três páginas: `index.html`, `sobre.html` e `projetos.html`.

---

## 📁 Estrutura do Projeto

```
meu-primeiro-site-express/
├── public/
│   ├── index.html
│   ├── sobre.html
│   └── projetos.html
└── index.js
```

---

## 🧪 Conteúdo do Arquivo `index.js`

```js
// Importa a biblioteca Express, que usamos para criar o servidor
const express = require('express');

// Cria uma instância do aplicativo Express
const app = express();

// Importa o módulo 'path', que ajuda a construir caminhos corretos entre pastas e arquivos
const path = require('path');

// Middleware que permite ao Express servir arquivos estáticos da pasta 'public'
// Isso quer dizer que arquivos HTML, CSS, JS e imagens dentro da pasta 'public'
// poderão ser acessados diretamente pelo navegador
app.use(express.static('public'));

// Rota para a página inicial (http://localhost:3000/)
app.get('/', (req, res) => {
  // Envia o arquivo index.html como resposta
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

// Rota para a página "Sobre" (http://localhost:3000/sobre)
app.get('/sobre', (req, res) => {
  // Envia o arquivo sobre.html como resposta
  res.sendFile(path.join(__dirname, 'public', 'sobre.html'));
});

// Rota para a página "Projetos" (http://localhost:3000/projetos)
app.get('/projetos', (req, res) => {
  // Envia o arquivo projetos.html como resposta
  res.sendFile(path.join(__dirname, 'public', 'projetos.html'));
});

// Inicia o servidor na porta 3000
app.listen(3000, () => {
  console.log('Servidor rodando em http://localhost:3000');
});
```

---

## 🌐 Conteúdo das Páginas HTML

Aqui estão os exemplos dos arquivos `.html`, que devem estar dentro da pasta `public`.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Página Inicial</title>
</head>
<body>
  <h1>Bem-vindo à Página Inicial!</h1>
  <a href="/sobre">Sobre</a> |
  <a href="/projetos">Projetos</a>
</body>
</html>
```

### `sobre.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Sobre</title>
</head>
<body>
  <h1>Sobre o Site</h1>
  <p>Essa é a página sobre.</p>
  <a href="/">Início</a>
</body>
</html>
```

### `projetos.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Projetos</title>
</head>
<body>
  <h1>Meus Projetos</h1>
  <p>Essa é a página de projetos.</p>
  <a href="/">Início</a>
</body>
</html>
```

---

## ✅ Desafio

Adicione uma nova página chamada `contato.html` e crie uma nova rota `/contato` para exibi-la no navegador!

---

## 🧠 O que aprendemos

- Como estruturar um site básico usando Express
- Como usar `express.static()` para servir arquivos HTML
- Como usar `res.sendFile()` para enviar páginas HTML específicas
