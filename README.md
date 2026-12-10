# Marcador digital — arquivos prontos

Firmware e jogos prontos do Marcador digital, para o aparelho baixar sozinho pela internet
(Configurações › Versão › Atualizar pela internet).

- `indice.json`: lista das versões (a mais nova primeiro) e o arquivo de cada aparelho.
- Releases `vX.Y.Z`: os arquivos de cada versão.
  - `app-<projeto>.bin`: só o programa, para a atualização pela internet ou pelo Wi-Fi do marcador.
  - `marcador-*.bin`: imagem completa para gravar pelo cabo (`gravar-<modelo>.bat`).
  - `arquivos-jogos.bin`: os modos de jogo (FaB, Magic, Commander, Lorcana, One Piece).

| Projeto | Aparelho |
|---|---|
| marcador_sorcery | Waveshare ESP32-S3-Touch-AMOLED-1.75C |
| marcador_knob | knob GUITION K518C |
| marcador_knob_f118 | knob GUITION F118C |
| marcador_box128 | Spotpear 1.28 BOX |

O código fica em outro repositório (privado). Este só recebe os arquivos prontos.
