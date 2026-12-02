# Agendador

Chamadas agendadas dos apps da duattech, rodando no GitHub Actions (grátis em repositório público).
Só tem o agendamento: o código dos apps fica nos repositórios deles, e cada token mora nos
segredos deste repositório.

| Workflow | Chama | Frequência |
|---|---|---|
| `comida-de-interior.yml` | `POST https://comidadeinterior.duattech.com/rotina` | a cada 15 min |
| `manter-vivo.yml` | commit de data em `vivo.txt` | dia 1 de cada mês |

O GitHub desliga o agendamento de repositório público que passa 60 dias sem commit;
o `manter-vivo` evita isso. O horário do GitHub pode atrasar alguns minutos.
