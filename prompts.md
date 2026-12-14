# Prompts utilizados

Este episódio foi produzido com um fluxo equivalente ao sugerido pelo desafio (roteiro com IA generativa → narração com modelos de voz → montagem do áudio), usando as ferramentas disponíveis no ambiente do autor. Abaixo estão os prompts e instruções usados em cada etapa.

## 1. Prompt de concepção e roteiro (IA generativa de texto)

> Produza um episódio de podcast em português brasileiro, bem caprichado, com dois apresentadores de vozes diferentes e naturais. Tema original: "Aprender fazendo: como agentes de IA viraram minha sala de aula". Conversa entre Wang Zijin e Scarlet, as duas IAs do autor sobre aprender por tentativa e erro, memória entre IAs, agentes trabalhando em cadeia (Sala MCP, debate por rodadas, decisão registrada), habilidades reutilizáveis (skills) e o contraste com cursos básicos de IA. Duração alvo de 5 a 8 minutos. Roteiro escrito para ser falado: frases completas, números por extenso, sem marcações de palco, sem emojis. Abertura apresentando o tema, segmentos com um ponto cada e passagens naturais entre os apresentadores, fechamento com a ideia central. Sem inventar fatos pessoais além do contexto conhecido do autor.

O roteiro final gerado a partir desse prompt está em [`roteiro.md`](roteiro.md) (cerca de 1.100 palavras, aproximadamente 6 minutos de fala).

## 2. Prompt de seleção de vozes (modelos de voz)

> Correção geral: as apresentadoras são Wang Zijin e Scarlet, as duas IAs do autor, com duas vozes femininas brasileiras de timbres distintos — a Wang Zijin com a voz atual dela e a Scarlet com outra voz feminina brasileira. Na capa, a Scarlet tem a aparência dela: mistura de Viúva Negra com Xanier.

Foram escolhidos dois modelos de voz feminina brasileira distintos da biblioteca de vozes do ambiente de produção e a narração foi sintetizada fala a fala a partir do roteiro, seguindo a regra do autor de usar sempre voz feminina em áudios.

## 3. Prompt da capa do episódio (IA generativa de imagem)

> Scarlet (long red hair, black tactical outfit with red details — a Black Widow and Xanier mix) and Wang Zijin as anime podcast hosts with headphones in a dark neon studio, crimson and teal speech bubbles and connected glowing nodes between them, no text. Wang Zijin wears a yellow SpongeBob shirt.

(Em português: Scarlet (cabelos vermelhos longos, roupa tática preta com detalhes vermelhos — mistura de Viúva Negra com Xanier) e Wang Zijin como apresentadoras de podcast em estilo anime, com fones de ouvido em um estúdio escuro iluminado por neon, balões de fala carmesim e verde-azulados e nós brilhantes conectados entre eles, sem texto. Wang Zijin veste uma camiseta amarela do Bob Esponja.)

Resultado em [`capa-scarlet.webp`](capa-scarlet.webp).

## 4. Instruções de produção e montagem

> Sintetizar cada fala do roteiro com a voz do respectivo apresentador, montar as falas em sequência com pausas naturais de conversa, gerar o arquivo final em MP3 e verificar caminho e duração antes da entrega. Episódio privado, sem publicação em feed.

A montagem foi automatizada pela ferramenta de produção de podcast do ambiente, gerando a versão só com as vozes ([`audio/podcast-voz-seca.mp3`](audio/podcast-voz-seca.mp3), 6 minutos e 53 segundos).

## 5. Prompt de mixagem — música de fundo e efeitos

> Põe música de fundo, efeitos. Pra parecer um podcast mesmo.

A partir desse pedido, o episódio ganhou produção de áudio completa, sem regerar as vozes:

- **Vinheta de abertura** curta (cerca de 3,6 segundos) com a trilha entrando, whoosh de entrada e motivo sonoro de duas notas, com fade para a primeira fala;
- **Cama musical de fundo** bem baixa sob as vozes, com *ducking* automático (a música recua quando há fala, para não competir com a inteligibilidade);
- **Efeitos pontuais de transição** entre os blocos do roteiro — whoosh suave e blip de interface, poucos e discretos;
- **Vinheta de encerramento** com a trilha voltando e fade-out;
- **Normalização de loudness** para o padrão de podcast: aproximadamente −16 LUFS integrados, pico verdadeiro abaixo de −1 dBTP, sem clipping.

A música é **original e sintetizada localmente** (síntese com Python/NumPy/SciPy e mixagem com FFmpeg): pads, baixo suave e arpejo esparso em clima lo-fi/ambiente tecnológico, progressão Am7–Fmaj7–Cmaj7–G6 a 72 BPM, com um ruído de vinil quase imperceptível. Nenhuma faixa de terceiros foi usada, então não há questão de direitos autorais. O episódio final mixado é [`audio/podcast.mp3`](audio/podcast.mp3), com 7 minutos e 2 segundos.
