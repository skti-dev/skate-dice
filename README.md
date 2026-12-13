# Skate Dice

Generate random skate tricks. Hit the button and Skate Dice rolls a stance, direction, spin, trick and number of tries for you to land it (the app UI is in Portuguese).

[Click here to visit!](https://skate-dice.vercel.app/)

![image](https://github.com/skti-dev/skate-dice/assets/38216218/475a1f78-66f3-4c3b-add5-d9e7795669a5)

## Features

- **Random trick roll** ("Sortear Manobra!"): picks a stance (Regular, Switch, Fakie, Nollie), a direction (Backside/Frontside), a spin (180/360) and a trick from a list of 31 tricks, plus 1 to 5 tries.
- Trick-aware rules: direction and spin only appear for tricks that support them; otherwise they show `---`. Some rolls return "Você decide!" ("you decide").
- Mark whether you landed the trick ("Acertou?") with a check or a cross.
- Session history of previous rolls and their results.

## Stack

- [Next.js](https://nextjs.org/) 12
- React 17
- Plain CSS (`assets/css`)

The stances, directions, spins and tricks live in `data/dummyData.js`.

## Running locally

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE).
