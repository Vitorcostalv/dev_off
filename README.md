# Meu Jogo

Jogo 2D top-down de exploração, narrativa e vida cotidiana no navegador. O projeto combina mapas, personagens e rotinas, progressão narrativa, trabalho, economia e convivência.

**Stack:** Phaser 3, TypeScript, Vite e mapas Tiled.

O código e os recursos ficam em [meu-jogo/](meu-jogo/). O [README do projeto](meu-jogo/README.md) reúne os controles, os sistemas e os comandos de verificação.

## Rodar localmente

Com Node.js 22 atualizado e npm, na raiz do clone:

```sh
cd meu-jogo
npm ci
npm run dev
```

Abra a URL local informada pelo Vite. Use WASD ou as setas para mover, E para interagir e Tab para abrir o inventário. As teclas podem ser remapeadas por **Opções → Teclas e controle**.

```sh
npm run build
npm run preview
```

O build gera `dist/`. Não é necessário reconstruir os recursos artísticos para a execução inicial. O repositório contém muitos recursos gráficos e de áudio, então o clone pode ser grande.

## Manutenção e estado

- [Documentação e controles completos](meu-jogo/README.md).
- [Checklist de pendências](meu-jogo/docs/PENDENCIAS.md): distingue sistemas entregues, parciais e planejados; contém detalhes de história e possíveis spoilers.
- `npm run verificar-tudo` roda verificadores de domínio; as suítes de navegador requerem Chrome e o servidor local, conforme o README interno.
- O progresso e as opções são mantidos no navegador via armazenamento local. Não limpe os dados da origem ou rode verificadores sobre o perfil da partida que deseja preservar. O jogo permanece em desenvolvimento.
