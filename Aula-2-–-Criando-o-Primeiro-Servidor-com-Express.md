
# 🚀 Aula 2 – Criando o Primeiro Servidor com Express

## 🎯 Objetivos da Aula

- Entender o que é o Express.js
- Instalar o Express em um projeto Node.js
- Criar o primeiro servidor com resposta de texto
- Compreender os conceitos de porta e requisição

---

## 📦 O que é o Express.js?

O **Express** é um framework para Node.js que facilita a criação de servidores web e APIs. Ele permite que a gente crie rotas, envie respostas e trate requisições de forma simples.

➡️ **Por que usar?** Porque é rápido, leve e muito usado no mercado!

---

## 🛠️ Criando um Servidor com Express

### ✅ Passo 1 – Criar uma nova pasta para o projeto

```bash
mkdir meu-servidor-express
cd meu-servidor-express
npm init -y
```

### ✅ Passo 2 – Instalar o Express

```bash
npm install express
```

O Express será adicionado na pasta `node_modules` e listado no `package.json`.

---

## ✏️ Criar o servidor

Crie um arquivo `index.js` com o seguinte conteúdo:

```js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Olá! Esse é meu primeiro servidor com Express.');
});

app.listen(3000, () => {
  console.log('Servidor rodando em http://localhost:3000');
});
```

### 🧠 Explicando o código

- `require('express')`: importa o módulo express
- `express()`: cria uma aplicação express
- `app.get('/')`: define uma rota GET na raiz `/`
- `res.send()`: envia uma resposta de texto
- `app.listen(3000)`: inicia o servidor na porta 3000

---

## ▶️ Executar o servidor

No terminal, execute:
```bash
node index.js
```

Acesse no navegador:  
🔗 [http://localhost:3000](http://localhost:3000)

Você verá a mensagem:
```
Olá! Esse é meu primeiro servidor com Express.
```

---

## 🧪 Desafio

1. Crie uma nova rota `/sobre`
2. Faça com que ela responda com o texto:
   ```
   Bem-vindo à rota Sobre! Aqui falamos sobre o projeto.
   ```

Dica:
```js
app.get('/sobre', (req, res) => {
  res.send('Bem-vindo à rota Sobre! Aqui falamos sobre o projeto.');
});
```

---

## ✅ Conclusão

Parabéns! Você:
- Instalou o Express
- Criou um servidor básico
- Criou suas primeiras rotas

Na próxima aula, vamos aprender sobre **métodos HTTP (GET, POST, PUT, DELETE)**. 👨‍💻

---
