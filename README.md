# Certificação de Clubes como Entidade Formadora — FAP

Website estático e responsivo, com as seguintes áreas:

- **Lista até 31.12.2027**: 81 clubes do ficheiro Excel enviado, com pesquisa e filtros por vertente e nível; publicada como definitiva a 18.12.2026.
- **Calendário especial de 2027**: esclarecimentos até **16.12.2026** (Professor Pedro Sequeira, pedro.sequeira@fpa.pt); em **18.12.2026** a lista foi publicada como **DEFINITIVA**, com as cinco retificações indicadas. Eventuais alterações futuras exigem atualizar os dados e o ficheiro Excel.
- Manual de Certificação da época 2026/2027, prazos de candidatura, benefícios, fatores de majoração/penalização, classificação e FAQ.
- Lista histórica de 71 clubes certificados até 31.12.2026, preservada em separado.

## Utilização

Abra `index.html` no navegador ou publique toda a pasta num alojamento estático (por exemplo, GitHub Pages). Guarde sempre a subpasta `assets` ao lado de `index.html`.

## Ficheiros

- `assets/fap-logo.png`: logótipo fornecido pelo utilizador.
- `assets/lista_provisoria_certificacao_2027.xlsx`: ficheiro Excel atualizado com os 81 clubes.
- `index.html`: interface, CSS, dados e funcionalidades em JavaScript.

## Atualizar clubes

Se forem recebidas retificações antes ou depois da publicação definitiva, atualize as entradas `provisionalClubs` em `index.html` e substitua o Excel em `assets`. Não confunda os dados atuais com a lista histórica `clubs` do período anterior.
