# GitQuest

<p align="center"><img src="docs/tela.webp" alt="Tela do GitQuest: questão, terminal simulado e trilha de níveis" width="100%"></p>

**[▶ Jogar agora](https://ramonvibe.github.io/git-trainer/)** · *EN:* Interactive Git training in the browser. You type real commands into a simulated terminal across 30 questions in 3 levels, with hints, badges and streaks. No install, no build. Runs fully offline on GitHub Pages; the optional Node server adds accounts, ranking and comments.

Treinamento interativo de Git em uma SPA estática, sem dependências ou build.

## Rodar o MVP

```bash
cd git-trainer
npm start
```

Abra `http://localhost:8080`.

Cada colega cria seu próprio acesso com nome e senha. O servidor salva usuários, progresso, ranking e comentários em `data.json` (esse arquivo não deve ser publicado nem versionado).

## Publicar

Suba a pasta em um servidor com Node.js e execute `npm start`. Para manter os dados durante reinícios, faça backup do `data.json`.

Se abrir apenas o `index.html`, a interface continua funcionando como demo local, mas login e ranking compartilhado só funcionam pelo `npm start`.
