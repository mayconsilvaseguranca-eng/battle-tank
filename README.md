# Armada — batalha naval

Batalha naval no navegador, feita principalmente para celular. Navios com formatos diferentes (L, T, Z e convés largo), rodadas em que todos atiram ao mesmo tempo, campanha solo e partidas online para até 10 jogadores.

- **Jogar:** `index.html`
- **Site:** https://mayconsilvaseguranca-eng.github.io/battle-tank/

## Modos

- **Campanha solo:** 8 missões contra bots, do iniciante ao veterano. O progresso fica salvo no navegador.
- **Treino livre:** escolha quantos bots, o tamanho da frota e as regras.
- **Sala online:** crie uma sala, mande o código ou o QR code e jogue com até 10 pessoas, todos contra todos ou em equipes de 2 a 5. Ninguém precisa de conta: a conexão usa servidores MQTT públicos e grátis (EMQX e HiveMQ), como o Damas & Truques. Quem cria a sala é o anfitrião; se ele sair, outro jogador assume.

## Como jogar

1. Posicione a frota. Toque num navio, toque no mar para ver onde ele fica e toque de novo para fixar. Use **Girar** e **Espelhar**, ou **Aleatório**.
2. Escolha um inimigo na barra de cima e toque numa casa do mar dele.
3. Quando todos travam a jogada (ou o tempo acaba), os tiros caem ao mesmo tempo.
4. Vence o último jogador ou a última equipe com algum navio flutuando.

## Navios

| Navio | Formato | Casas | Habilidade |
|---|---|---|---|
| Porta-aviões | convés largo | 6 | Reconhecimento 3×3 |
| Encouraçado | linha | 5 | Salva de 3 tiros |
| Submarino | linha | 3 | Torpedo que corre até 6 casas |
| Destróier | L | 4 | — |
| Fragata | T | 4 | — |
| Corveta | Z | 4 | — |
| Lancha | linha | 2 | — |

Temas visuais: **Marinha de Aço**, **Piratas** e **Vikings** (escolha no menu).

## Regras para salas grandes

- A frota e o mar diminuem com mais gente: 11×11 para 2–3 jogadores, 10×10 para 4–6, 9×9 para 7–10.
- Com 5 ou mais vivos, cada mar aceita no máximo 3 tiros por rodada.
- Depois de algumas rodadas vem a **tempestade**: o tiro normal acerta 2 casas.

## Publicar no GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, pasta `/ (root)` → Save.

O jogo anterior deste repositório (Lendas da Masmorra) continua no histórico do Git.
