<h1 align="center">SmartestChatBot</h1>
<p align="center">
  <img src="assets/banner.svg" alt="SmartestChatBot banner: a small chatbot client for the Lebyy API" width="100%">
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/smartestchatbot"><img alt="npm version" src="https://img.shields.io/npm/v/smartestchatbot?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/smartestchatbot"><img alt="npm downloads" src="https://img.shields.io/npm/dt/smartestchatbot?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/SmartestChatBot/blob/master/LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/npm/l/smartestchatbot?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/SmartestChatBot/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/Lebyy/smartestchatbot?style=for-the-badge"></a>
  <a href="https://discord.gg/pndumb6J3t"><img alt="Support Discord" src="https://img.shields.io/badge/Chat-Discord-7289d9?style=for-the-badge&logo=discord"></a>
</p>

## 🤖 What it does

SmartestChatBot is a small client for the Lebyy API chatbot endpoint. Pass a token, a message, and a language code, and it returns a reply. The client translates the question to English when needed and translates the reply back.

The package is intended for entertainment use.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Request flow: a message and language code go to Client.chat(), then to the Lebyy API chatbot endpoint with the token, then back as a translated reply." width="100%">
</p>

`Client` uses `superagent` for the request and `translatte` for the language handling. Both dependencies are declared in `package.json`.

## 🚀 Quick example

```js
const smartestchatbot = require("smartestchatbot");

const client = new smartestchatbot.Client("API_TOKEN");

client.chat(
  {
    message: "Hello, how are you?",
    name: "SmartestChatBot",
    master: "CoolOwnerName",
    user: 1234567890,
  },
  "en"
).then((reply) => {
  console.log(reply);
});
```

Pass a Lebyy API token to `new Client(token)`. The client calls `https://api.lebyy.me/api/chatbot` with that token in the `Authorization` header.

## 🌍 Languages

The `language` argument is checked with `translatte`. English uses `en` and skips translation. Other values are translated in and out by the client.

## 🧩 TypeScript

TypeScript typings are included at `typings/index.d.ts`.

## 🔗 Links

- [npm package](https://www.npmjs.com/package/smartestchatbot)
- [Example Discord bot](https://github.com/Lebyy/SmartestChatBot-Example)
- [Support Discord](https://discord.gg/pndumb6J3t)
- [Issues](https://github.com/Lebyy/SmartestChatBot/issues)

## 🙌 Credits

Built by **Lebyy**.

## 📝 License

[Apache 2.0](https://github.com/Lebyy/SmartestChatBot/blob/master/LICENSE)
