# Quiz Computacional

Plataforma gamificada com dois quizzes independentes:

- **Quiz Linux** — estética minimalista/quente (inspiração Claude/Anthropic)
- **Quiz Windows** — estética Frutiger Aero (vidro, azul/verde, otimismo Vista/7)

Cada sistema tem 3 níveis (Iniciante, Intermediário, Difícil), 10 questões por
nível, troféus por perfeição, desbloqueio por 7/10, **Hardcore de 30 questões**
(primeira Hiper Fácil, última Hiper Impossível, meio embaralhado) e troféu
final por 30/30, que revela a Sala Secreta. A Sala de Troféus separa troféus
Linux, Windows e Gerais, com os troféus finais gigantes no rodapé, revelados pela
rolagem. O hub violeta (identidade própria) mostra progresso, troféus e estado.

## Rodar

Abra `index.html` direto no navegador (funciona via `file://`, sem servidor).
No desktop, o quiz exige tela cheia; no celular não. Progresso vai em
`localStorage` (chave `quiz-computacional-v1`), separado por sistema, e o botão
"Zerar progresso" apaga por sistema mediante confirmação.

## Validado

- `sloplint` (Hallmark): 0 FAIL, 0 REFLEX, 0 WARN (arquivo único é waiver registrado no stamp).
- Smoke test com browser real: hub, níveis, desbloqueio 7/10, troféu de nível,
  Hardcore 30/30, troféu final, Sala Secreta, dica troll no Hardcore, reset com
  confirmação, tema Windows (Frutiger Aero) e tema Linux, troféus derivados do
  estado sem números inventados.
