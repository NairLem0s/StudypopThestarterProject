
# StudyPop

Transforma as disciplinas e os temas que estás a estudar em quizzes de 10 perguntas, gerados por IA em segundos. Feito para estudantes que querem treinar para os testes sem perder horas a inventar perguntas. Recebes feedback a cada resposta e uma pontuação no fim.

**Ver online:** https://agent-6b1db6bf51dbb3a--studypopthestarterproject.netlify.app/

**Ver também:** [Pitch (30 s)](https://studypopthestarterproject.netlify.app/pitch/pitch-30s.mp4) · [Motion da app](https://studypopthestarterproject.netlify.app/pitch/video.html)

## Como funciona

1. **Input** – escolhes uma disciplina e o tipo de quiz: **por tema** (um só tema) ou **geral** (todos os temas da disciplina).
2. **IA** – a app envia a disciplina e os temas para uma Netlify Function, que pede à OpenAI 10 perguntas e valida a resposta.
3. **Output** – respondes a 10 perguntas de escolha múltipla e verdadeiro/falso, com feedback imediato e pontuação final.

As disciplinas e os temas ficam guardados no `localStorage` do browser. Não há contas nem base de dados.

## Stack e decisões

| Camada | Escolha | Porquê |
| --- | --- | --- |
| Frontend | HTML, CSS e JavaScript num só ficheiro (`index.html`) | Simples de editar e de publicar, sem build nem dependências. |
| API | Netlify Function (`netlify/functions/chat.js`) + API da OpenAI | A API key fica só no servidor (`OPENAI_API_KEY`) e nunca chega ao browser. A função também valida as perguntas antes de as devolver. |
| Deploy | Netlify, ligado a este repositório no GitHub | Cada push publica o site e a função juntos, de graça. |

## Testes e próximos passos

**O que aprendi com os testes**
- As variáveis de ambiente do Netlify só entram em deploys feitos depois de serem criadas. É preciso fazer um novo deploy depois de adicionar a key.
- Os erros da OpenAI ficam nos logs da função (*Logs → Functions → chat*), não na app. É aí que se descobre a causa.
- _[Acrescenta aqui o que observaste ao pôr pessoas a usar a app.]_

**v2**
- Mostrar a explicação de cada resposta depois de responder.
- Guardar o histórico de pontuações para ver a evolução por tema.
- Contas de utilizador, para os dados não ficarem presos a um browser.
