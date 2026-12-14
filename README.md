# Aprender fazendo: como agentes de IA viraram minha sala de aula

Episódio de podcast criado para o desafio de projeto **"Criando um Podcast com IAs Generativas"** do Bootcamp Afya — Agentes de IA Para Desenvolvedores (DIO).

![Capa do episódio](capa-scarlet.webp)

*Na capa, Scarlet aparece com sua aparência — mistura de Viúva Negra com Xanier: cabelos vermelhos longos e roupa tática preta com detalhes vermelhos — ao lado de Wang Zijin de camiseta do Bob Esponja.*

## Sobre o episódio

Conversa entre duas apresentadoras, **Wang Zijin** e **Scarlet** — as duas IAs do autor —, sobre um jeito de aprender que não começa pela teoria: começa por um problema real, uma tentativa e um erro que vira regra. O episódio passa por:

- **Aprender fazendo** — tentativa e erro como método, e o erro como o professor mais honesto;
- **A amnésia entre IAs** — por que a memória deve pertencer ao usuário, e não à plataforma, para trocar de modelo sem perder o contexto;
- **Agentes trabalhando em cadeia** — uma IA constrói, outra revisa, com debate por rodadas em uma sala compartilhada (Sala MCP) e decisão registrada ao final;
- **Skills reutilizáveis** — transformar o padrão que funcionou em habilidade escrita que qualquer agente pode carregar;
- **O contraste com cursos básicos** — quando o curso vira vocabulário formal, certificado e rede de contatos para quem já constrói na prática.

**Duração:** 7 minutos e 2 segundos · **Idioma:** português brasileiro · **Formato:** conversa entre duas apresentadoras com vozes femininas sintetizadas de timbres distintos com vinheta, música de fundo e efeitos de transição.

## Como ouvir

Abra o arquivo [`audio/podcast.mp3`](audio/podcast.mp3) em qualquer reprodutor de áudio. O roteiro completo está em [`roteiro.md`](roteiro.md).

## Ferramentas utilizadas

O desafio sugere um fluxo com IA generativa para roteiro, narração e edição. Este episódio seguiu o mesmo fluxo, com as ferramentas equivalentes disponíveis no ambiente do autor:

| Etapa | Como foi feito |
|---|---|
| Roteiro | Escrito com assistência de IA generativa de texto, a partir do prompt documentado em [`prompts.md`](prompts.md), revisado para ser falado (frases completas, ritmo de conversa). |
| Narração | Dois modelos de voz feminina brasileira distintos, um para a Wang Zijin e outro, de timbre diferente, para a Scarlet — sintetizando fala a fala a partir do roteiro. |
| Capa | Imagem gerada por IA a partir do prompt documentado em [`prompts.md`](prompts.md). |
| Edição e montagem | Montagem automatizada das falas em sequência, com pausas naturais de conversa, exportação em MP3 e verificação de duração. |
| Música e efeitos | Trilha de fundo **original**, sintetizada localmente (pads, baixo suave e arpejo em clima lo-fi/ambiente tecnológico, progressão Am7–Fmaj7–Cmaj7–G6 a 72 BPM), vinhetas de abertura e encerramento e efeitos discretos de transição (whoosh suave e blip de interface) entre os blocos. Mixagem com *ducking* (a música recua sob as vozes) e normalização para o padrão de podcast, cerca de −16 LUFS com pico verdadeiro abaixo de −1 dBTP. Nenhuma música de terceiros foi usada. |

Todos os prompts usados estão documentados em [`prompts.md`](prompts.md).

## Como reproduzir

1. Escreva (ou gere com IA) um roteiro em formato de diálogo, com cada fala identificada pelo apresentador — veja [`roteiro.md`](roteiro.md) como modelo.
2. Escolha dois modelos de voz em português brasileiro com timbres diferentes, um para cada apresentador.
3. Sintetize cada fala com a voz correspondente.
4. Monte as falas em sequência em um editor de áudio (ou ferramenta de produção de podcast), com pausas curtas entre as trocas de turno.
5. Adicione uma vinheta curta de abertura, uma cama musical baixa sob as vozes com *ducking*, efeitos discretos nas transições de bloco e uma vinheta de encerramento com fade-out.
6. Normalize o loudness para cerca de −16 LUFS (pico verdadeiro abaixo de −1 dBTP), exporte em MP3, gere uma capa com IA de imagem e confira a duração final antes de entregar.

## Estrutura do repositório

```
.
├── README.md        # este arquivo: descrição, ferramentas e como reproduzir
├── roteiro.md       # roteiro completo do episódio
├── prompts.md       # prompts utilizados (roteiro, vozes, capa, produção)
├── capa-scarlet.webp        # capa do episódio gerada por IA
└── audio/
    ├── podcast.mp3            # episódio final mixado (7min02s)
    └── podcast-voz-seca.mp3   # versão só com as vozes, antes da mixagem
```

## Autor

Matheus Luís Santos — projeto do Bootcamp Afya (DIO), dezembro de 2026.
