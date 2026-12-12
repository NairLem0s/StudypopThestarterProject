# StudyPop

App web de estudo com quizzes. Guardas as tuas disciplinas e temas, escolhes o que queres praticar e a app gera um quiz de 10 perguntas com IA.

🔗 **Online:** https://agent-6b1db6bf51dbb3a--studypopthestarterproject.netlify.app/

## O que faz

- **Aprender** – adiciona disciplinas e, dentro de cada uma, os temas que estás a estudar.
- **Disciplinas** – vê tudo o que guardaste, edita ou elimina temas e inicia um quiz.
- **Fazer quiz** – escolhe uma disciplina e o tipo de quiz:
  - **Por tema:** perguntas só sobre um tema.
  - **Quiz geral:** perguntas sobre todos os temas da disciplina.
- O quiz tem **10 perguntas** de escolha múltipla e verdadeiro/falso, com feedback imediato, explicação e pontuação final.

Os dados (disciplinas e temas) ficam guardados no `localStorage` do teu browser. Não há contas nem base de dados, por isso não são partilhados entre dispositivos.

## Como usar

1. Abre a app e vai a **Aprender**. Já vêm algumas disciplinas de exemplo.
2. Adiciona uma disciplina e os temas que queres estudar.
3. Vai a **Fazer quiz**, escolhe a disciplina e o tipo de quiz (por tema ou geral).
4. Clica em **Começar quiz**. Enquanto a IA gera as perguntas, o botão mostra "A gerar perguntas…".
5. Responde às 10 perguntas e vê o resultado no fim.

Se a geração falhar, aparece um aviso vermelho por cima do botão. Podes tentar outra vez.
