<h1 align="center">🌐 Mini Site MVC</h1>

<p align="center">Estudo guiado de um site com três páginas em Node.js, Express e EJS.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black" alt="EJS">
  <img src="https://img.shields.io/badge/MVC-37474F?style=flat-square" alt="MVC">
  <img src="https://img.shields.io/badge/Inteli-2E2640?style=flat-square" alt="Inteli">
</p>

---

## 📖 O que tem aqui

O [guia comentado](MVC-basico/rep.md) mostra, passo a passo, como montar um site com as páginas **Início**, **Sobre** e **Contato** usando a arquitetura MVC.

```mermaid
flowchart LR
    N[Navegador] --> R[Rotas] --> C[Controllers] --> V[Views EJS] --> N
```

## 🧠 Conceitos

- Separação entre rotas, controllers e views.
- Reuso de cabeçalho e rodapé com *partials* no EJS.
- Arquivos estáticos servidos pelo Express.

## 📁 Estrutura

```
MVC-basico/
├── package.json    # dependências: Express e EJS
└── rep.md          # guia com o código de cada arquivo
```

O material tem como base o [mvc-boilerplate](https://github.com/afonsobrandaointeli/mvc-boilerplate), usado nas aulas. A aplicação completa que fiz depois está em [mvc-mirela-aulas](https://github.com/Mirelasbianchi/mvc-mirela-aulas).

---

<p align="center">Feito por <a href="https://github.com/Mirelasbianchi"><b>Mirela Bianchi</b></a> · <a href="https://www.linkedin.com/in/mirela-bianchi-608601254/">LinkedIn</a></p>
