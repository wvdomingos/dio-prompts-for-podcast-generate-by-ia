<p align="center">
  <img
    src="./assets/cover.png"
    width="300"
    alt="Capa do podcast podWVD - IA com Segundo Cérebro"
  />
</p>

<p align="center">
  <a href="https://dio.me/">
    <img
      src="https://img.shields.io/badge/DIO-Desafio_de_Projeto-28DA77?logo=youtube"
      alt="DIO - Desafio de Projeto"
    />
  </a>
  <img
    src="https://img.shields.io/badge/podWVD-IA_%26_Segundo_C%C3%A9rebro-00B4D8"
    alt="podWVD - IA & Segundo Cérebro"
  />
</p>

<p align="center">
  <strong>Preview do episódio #01</strong>
</p>

<div align="center">
  <audio src="output/podcast_editado.MP3" controls title="podWVD #01 - IA com Segundo Cérebro"></audio>
</div>

# podWVD — Podcast Gerado por IAs

> ℹ️ **NOTE:** Projeto desenvolvido para o Desafio de Projeto **"Criando um Podcast com IAs Generativas"** da [DIO](https://dio.me/), a partir do fork de referência de [Felipe Aguiar](https://github.com/felipeAguiarCode/prompts-for-podcast-generate-by-ia).

O **podWVD** é um podcast com estilo **tecnológico, moderno e profissional**, focado em **IA com Segundo Cérebro** — explorando como combinar ferramentas de Inteligência Artificial com gestão de conhecimento pessoal (PKM) para aumentar produtividade, retenção de aprendizado e velocidade de entrega.

## 💻 Tecnologias e Ferramentas

- **Roteiro e Prompts:** ChatGPT / LLMs
- **Capa e Identidade Visual:** Midjourney / Geração de Imagem por IA
- **Síntese de Voz (TTS):** ElevenLabs / Edge TTS
- **Edição e Finalização:** CapCut / Audacity

## 📂 Estrutura do Repositório

```text
├── assets/
│   └── cover.png                 # Capa oficial do podWVD
├── output/
│   ├── synthesized_audio.mp3     # Áudio bruto sintetizado por IA
│   └── podcast_editado.MP3       # Áudio final editado do episódio #01
├── src/
│   ├── roteiro.md                # Roteiro completo do episódio #01
│   └── prompts/
│       ├── chatgpt.md            # Esteira de prompts de texto e roteiro
│       └── midjourney.md         # Prompts de geração de capa e identidade visual
└── README.MD
```

## ✨ Como foi feito

1. **Identidade e Roteiro:** definição de tom, título, pauta e texto falado usando os prompts em [`src/prompts/chatgpt.md`](./src/prompts/chatgpt.md).
2. **Roteiro Final:** consolidação do texto otimizado para TTS em [`src/roteiro.md`](./src/roteiro.md).
3. **Geração de Voz:** síntese do áudio em português do Brasil salva em `output/synthesized_audio.mp3`.
4. **Edição:** versão final tratada e salva em `output/podcast_editado.MP3`.
5. **Capa:** arte gerada com base nos prompts em [`src/prompts/midjourney.md`](./src/prompts/midjourney.md) e salva em `assets/cover.png`.

## 🎙️ Episódio #01 — IA com Segundo Cérebro

- **Tema:** Como transformar notas e referências digitais em um sistema ativo de conhecimento com IA.
- **Tópicos abordados:**
  - O que é um Segundo Cérebro e por que ele perde valor sem manutenção.
  - Como conectar IA ao seu contexto pessoal (busca semântica, síntese e conexões).
  - Fluxo prático em 3 passos para começar hoje com Markdown.

## 👨‍💻 Autor

- **Wander Domingos** — [GitHub](https://github.com/wvdomingos)

---

Baseado no desafio original de [Felipe Aguiar](https://github.com/felipeAguiarCode) na [DIO](https://dio.me/).
