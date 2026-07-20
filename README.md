# Weblar · Sites

Repositório de hospedagem dos sites entregues pela **Weblar** — o serviço de criação de sites para pequenos negócios.

🔗 Site principal: [weblar.app.br](https://weblar.app.br)

---

## Pra que serve este repositório

Aqui ficam hospedados, de graça via **GitHub Pages**, os sites que a Weblar cria para seus clientes. Cada projeto vive em uma subpasta e fica no ar num endereço próprio, sem custo de hospedagem enquanto o cliente decide (ou não) por um domínio próprio.

O endereço base de qualquer site aqui é:

```
https://weblarbr.github.io/sites/<pasta-do-cliente>/
```

## Estrutura

```
sites/
├── weblarapps/          → hub de demonstração da Weblar
│   ├── index.html       → vitrine: o que a Weblar entrega, planos, como funciona
│   └── mostras/         → galeria de sites-exemplo
└── <cliente>/           → um site entregue por cliente
    └── index.html
```

## Como publicar um site novo

1. Criar uma pasta com o nome do cliente (ex: `cafe-da-esquina/`).
2. Colocar o `index.html` (e assets) dentro dela.
3. Fazer commit na branch `main`.
4. Em ~1–2 minutos o site fica no ar em `weblarbr.github.io/sites/<pasta>/`.

O GitHub Pages já está configurado para servir a branch `main` a partir da raiz (`/root`).

## Domínio próprio

Quando um cliente quiser um domínio próprio (ex: `seunegocio.com.br`), o site pode ser apontado para lá — o endereço `weblarbr.github.io` funciona como entrega inicial gratuita e prévia.

---

© 2026 Weblar · feito por Dias Inc.
