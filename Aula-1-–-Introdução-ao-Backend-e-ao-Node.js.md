
# 📚 Aula 1 – Introdução ao Backend e ao Node.js

## 🎯 Objetivos da Aula

- Compreender o que é Backend
- Entender o que é Node.js e para que serve
- Configurar o ambiente de desenvolvimento
- Criar o primeiro projeto Node.js com um console simples

---

## 🔎 O que é Backend?

O **backend** é a parte de um sistema que roda "por trás das cortinas". Ele é responsável por:
- Receber requisições do navegador (frontend)
- Processar dados
- Fazer cálculos ou buscar dados no banco de dados
- Enviar uma resposta de volta

➡️ **Exemplo**: Quando você entra no site de uma loja e vê os produtos, esses produtos vieram do backend!

---

## ⚙️ O que é Node.js?

O **Node.js** é um ambiente de execução do JavaScript no servidor. Com ele, podemos:
- Criar servidores web
- Conectar com bancos de dados
- Criar APIs para sites e apps

➡️ **Vantagem**: usamos JavaScript tanto no frontend quanto no backend!

---

## 🛠️ Configuração do Ambiente

### ✅ Passo 1 – Instalar o Node.js

Acesse o site oficial e baixe a versão recomendada:
🔗 https://nodejs.org

Verifique a instalação no terminal:
```bash
node -v
npm -v
```

### ✅ Passo 2 – Instalar o Visual Studio Code

Baixe o editor de código gratuito:
🔗 https://code.visualstudio.com/

---

## 📁 Criando o Primeiro Projeto Node

### 1. Criar a pasta do projeto

Abra o terminal e execute:
```bash
mkdir meu-backend
cd meu-backend
```

### 2. Iniciar o projeto Node.js

```bash
npm init -y
```

Isto criará um arquivo chamado `package.json` com as informações básicas do projeto.

---

## ✏️ Criando o Arquivo Principal

### 1. Criar o arquivo `index.js`

No VS Code, crie o arquivo `index.js` com o conteúdo abaixo:

```js
console.log("Servidor rodando!");
```

### 2. Executar o programa

No terminal, dentro da pasta do projeto, execute:
```bash
node index.js
```

### 🟢 Resultado esperado:
```
Servidor rodando!
```

---

## 🧠 Atividade Prática

1. Crie um projeto chamado `meu-primeiro-node`
2. Escreva um `console.log()` com a mensagem:
   ```
   Olá, eu sou o [Seu Nome] e estou aprendendo Node.js!
   ```
3. Execute o projeto no terminal usando `node index.js`

---

## 💡 Dica

Se quiser, crie diferentes mensagens com `console.log()` para treinar:
```js
console.log("Hoje é um ótimo dia para programar!");
console.log("Vamos dominar o backend!");
```

---

## ✅ Conclusão

Parabéns! Você:
- Entendeu o que é backend e Node.js
- Instalou as ferramentas
- Criou seu primeiro projeto Node.js

Na próxima aula, vamos aprender a criar um servidor com o Express! 🚀

---
