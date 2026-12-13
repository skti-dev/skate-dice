# Skate Dice

Gerador de manobras de skate: um botão sorteia base, direção, giro, manobra e quantas tentativas você tem para acertar.

[![Demo](https://img.shields.io/badge/demo-online-2ea44f)](https://skate-dice.vercel.app/)
![Next.js 12](https://img.shields.io/badge/Next.js-12-000000?logo=nextdotjs)
![React 17](https://img.shields.io/badge/React-17-61dafb?logo=react&logoColor=black)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

![Manobra sorteada (Nollie Backside 360 Heelflip) marcada como acertada](docs/images/sorteio.png)

**[Abrir a demo](https://skate-dice.vercel.app/)** · [Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Para quem anda de skate e quer um desafio na próxima sessão, sozinho ou com os amigos. Não precisa de conta nem chave; abre direto no navegador, inclusive no celular.

| Facilidade de uso | Status |
|---|---|
| Abre e usa | Funcional |

## Funcionalidades

- Sorteio de base (Regular, Switch, Fakie ou Nollie), manobra (30 na lista) e de 1 a 5 tentativas.
- Direção (Backside/Frontside) e giro (180/360) só aparecem nas manobras que permitem; nas outras, mostra `---`.
- Alguns sorteios vêm como "Você decide!".
- Marcação de acerto ou erro da manobra atual.
- Histórico dos sorteios anteriores e seus resultados, mantido enquanto a página está aberta.

## Imagens

| Histórico | No celular |
|---|---|
| ![Painel de histórico com sorteios anteriores, acertos e erros](docs/images/historico.png) | ![Tela do app no celular com uma manobra marcada como errada](docs/images/celular.png) |

## Como usar

### Online

Abra **https://skate-dice.vercel.app/** e toque em "Sortear Manobra!". Marque se acertou e, a partir do segundo sorteio, abra o histórico no ícone de relógio.

### Rodar localmente

Requisitos: [Node.js](https://nodejs.org/) 12.22 ou mais novo e npm.

```bash
git clone https://github.com/skti-dev/skate-dice.git
cd skate-dice
npm install
npm run dev
```

Abra http://localhost:3000.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento (`next dev`) |

## Configuração

Não há variáveis de ambiente: as manobras ficam no próprio código, em `data/dummyData.js`.

## Stack

- [Next.js](https://nextjs.org/) 12
- React 17
- CSS puro

## Estrutura

```
├── pages/          # página única do app
├── components/     # botão, resultado do sorteio, histórico, título e rodapé
├── data/           # bases, direções, giros e manobras
└── assets/css/     # estilos
```

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE).

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
