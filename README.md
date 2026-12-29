# Metal Saga — Tradução PT-BR

![Capa da tradução](imagens/capa.jpg)

Tradução independente de **Metal Saga** (PlayStation 2) para português brasileiro, feita a partir da versão americana do jogo.

## Download

**[Baixar a versão mais recente](https://github.com/KernellTozi/MetalSagaTraducao/releases/latest)**

Baixe o arquivo `MetalSaga-PTBR-v071-Patch.zip` (1,2 MB). Ele traz o patch e um aplicador para Windows, que cria a ISO em português a partir da sua. **O jogo não está incluído.**

## Imagens

![Diálogo com Nina em português](imagens/01_dialogo.jpg)

![Lista de procurados em português](imagens/02_procurados.jpg)

## Instalação

Você precisa de Windows de 64 bits, do emulador [PCSX2](https://pcsx2.net/) já configurado e da sua própria ISO americana original.

1. Extraia **todos** os arquivos do ZIP para uma pasta.
2. Abra `Aplicar-Patch.cmd` e escolha a ISO americana original.
3. Aguarde. O aplicador confere a sua ISO e cria `MetalSaga-PTBR-v071.iso` na mesma pasta dela. Deixe pelo menos 2 GB livres ali.
4. Abra a ISO nova no PCSX2.

Funciona sem internet, e a sua ISO original não é alterada. Dúvidas, outros sistemas e como atualizar: [guia de instalação](docs/INSTALACAO.md).

## A ISO certa

| | |
| --- | --- |
| Jogo | Metal Saga (USA / NTSC-U), código SLUS-21293 |
| Tamanho | 1.704.427.520 bytes |
| CRC32 | `34965413` |
| SHA-256 | `ef8405bf9e34bffd7846bcf3386a73464864823e20cd46ee9dacec514028b403` |

ISOs já traduzidas, modificadas ou convertidas para CHD não servem.

## O que foi traduzido

- História, diálogos, conversas com NPCs e missões.
- Menus, batalha, lojas, itens, equipamentos, habilidades, diário e Satcom.
- Minijogos, com regras, comandos e resultados.
- Gráficos com texto, como menus, botões e painéis.

Ficaram em inglês, de propósito, os nomes de personagens, tanques, cidades, inimigos e procurados, além de termos como Hunter, Soldier, MAIN, SUB e SE. Isso preserva a identidade do jogo e ajuda quem procura detonados. As escolhas estão no [glossário](docs/glossario.md).

## Bom saber

- A tradução foi testada no PCSX2, com o jogo terminado, todos os procurados derrotados e todas as missões secundárias completas. Outros emuladores e o console não foram testados.
- Treze rótulos curtos com o nome de quem fala, como Worker e Man, continuam em inglês por uma limitação técnica.

Achou um erro de texto ou um problema? [Abra uma issue](https://github.com/KernellTozi/MetalSagaTraducao/issues/new/choose), de preferência com uma captura de tela. Não envie ISO, BIOS nem saves.

## O que há neste repositório

Para jogar, basta o download acima. As pastas guardam o trabalho por trás da tradução:

| Pasta | O que tem |
| --- | --- |
| [`docs/`](docs) | Guia de instalação, glossário e documentação técnica |
| [`imagens/`](imagens) | Capa e capturas de tela |
| [`release/`](release) | Código do aplicador do patch |
| [`translations/`](translations) | Textos e decisões de tradução |
| [`tools/`](tools) | Ferramentas em Python para extrair, reinserir e conferir os textos |
| [`tests/`](tests) | Testes automáticos das ferramentas |
| [`reports/`](reports) | Relatórios de conferência de cada versão |
| [`atalhos/`](atalhos) | Atalhos de quem desenvolve. Não servem para instalar a tradução |

[Documentação](docs/README.md) · [Como contribuir](CONTRIBUTING.md) · [Autoria e distribuição](AVISOS.md)

## Créditos

Kernell Tozi: coordenação, escolhas de tradução e testes. Tradução dos textos, modificações técnicas e ferramentas feitas com inteligência artificial, principalmente o Codex (OpenAI). O patch usa o [xdelta3](https://github.com/jmacd/xdelta), de Joshua MacDonald. O [PCSX2](https://pcsx2.net/) é mantido por sua própria equipe.

Tradução sem fins lucrativos, feita por fã. Metal Saga pertence aos seus donos. Não venda nem distribua junto com a ISO.
