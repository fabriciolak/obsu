# ps2port

Instala seus jogos de PS2 no Linux como se fossem apps nativos: ícone no menu, abre direto em tela cheia e não mostra o emulador.

Por trás roda o [PCSX2](https://pcsx2.net) (AppImage oficial, baixado automaticamente). Você precisa dos **seus** dumps de jogos e do BIOS do **seu** PS2. O ps2port não baixa nem distribui nenhum dos dois.

## Instalar

```bash
chmod +x ps2port
./ps2port setup --bios ~/Downloads/bios-ps2   # uma vez só
ps2port install "God of War (USA).iso" --cover capa.png --desktop
```

O jogo aparece no menu de aplicativos como "God of War". Também dá pra abrir pelo terminal com `ps2-god-of-war`.

## Instalador de um clique

```bash
ps2port pack "God of War (USA).iso" --cover capa.png
./god-of-war-ps2.run          # em qualquer Linux: instala e cria o atalho
```

## Comandos

| Comando | O que faz |
|---|---|
| `setup --bios <pasta>` | baixa o runtime, instala o BIOS e cria a config padrão (tela cheia, 2x resolução) |
| `install <iso>` | instala o jogo (`--name`, `--cover`, `--link`, `--move`, `--desktop`) |
| `pack <iso>` | gera um instalador `.run` |
| `list` / `play <slug>` / `remove <slug>` | gerencia os jogos |
| `update` | atualiza o PCSX2 |
| `doctor` | verifica a instalação |

Formatos: `iso chd cso zso cue gz elf`. Os saves ficam em `~/.config/PCSX2/memcards`.
