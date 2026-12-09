# Dojo da Quebrada

Jogo de luta 3D em terceira pessoa no celular e no computador. Você é um aluno de faixa azul de um dojo da quebrada e enfrenta os dojos rivais. Vença o mestre de cada dojo e aprenda o golpe especial dele — para usar nas próximas lutas.

## Como jogar

- **Andar:** joystick virtual (celular) ou WASD (teclado)
- **Soco:** botão de soco / tecla J
- **Chute:** botão de chute / tecla K
- **Defesa:** segure o botão de defesa / tecla L
- **Especial:** botão de especial quando o medidor estiver cheio / tecla Espaço
- **Pausa:** botão "II" no topo da luta (ou Esc/P no teclado) — congela a luta e abre o card de pausa, com continuar, recomeçar ou sair da luta

Acertar golpes enche o medidor de especial. A luta dura 99 segundos: quem zerar a vida do outro primeiro vence. Se o tempo acabar, vence quem tiver mais vida.

## Os rivais

- **Diego — Dojo Rival, faixa vermelha.** Derrote-o e aprenda o **Chute Giratório**.
- **Rafael "Cobra" — Dojo do Morro, faixa marrom.** Desbloqueia ao vencer o Diego. Mais rápido, com 120 de vida e o golpe **Mordida da Cobra** (dois socos com avanço). O dojo dele é uma noite fria: luz de lua azulada, piso tingido, borda do tatame vermelho-escura e as faixas GARRA e COBRA na parede — o do Diego segue o dojo quente de sempre, com FORÇA e RESPEITO.

O especial do jogador é o golpe equipado no menu: cada golpe aprendido aparece como uma ficha tocável — toque para equipar no botão de especial. Aprender um golpe novo equipa ele automaticamente, mas dá para voltar a usar qualquer golpe já aprendido. Vitórias e golpes ficam salvos no aparelho — pode fechar e voltar depois que o progresso continua lá.

Antes de cada luta, tocar no card do rival abre a tela de **confronto (VS)**: você contra o mestre, com as faixas dos dois lados, a provocação dele e o golpe em jogo — "Derrote-o para aprender: Chute Giratório" (ou "Revanche", se o golpe já for seu). O botão **Lutar** começa a luta (Enter ou Espaço também começam), e **Voltar** retorna ao menu. A revanche pelo botão "Jogar de novo" da tela de fim de luta vai direto para a luta, sem passar pela VS.

O menu tem o botão **Novidades**: abre o painel "O que mudou no dojo", com as melhorias do jogo ciclo a ciclo — a mais recente primeiro. Enquanto houver mudança não vista, o botão mostra o selo dourado **NOVO**; abrir o painel marca como visto e o selo some (o visto fica salvo no aparelho). O menu também tem o botão **Medalhas**: abre o painel com as 8 conquistas do dojo (primeira vitória, caçador de mestres, combo de 8, vencer quase intacto, treino no saco e faixa preta, entre outras), com o selo de progresso n/8; cada medalha conquistada aparece dourada e as que faltam mostram o objetivo. Conquistar uma medalha aparece numa caixa dourada na tela de fim de luta — e as medalhas do treino aparecem numa caixa dourada no menu ao sair do saco, e o progresso antigo já conta: quem já venceu lutas ou treinou ganha as medalhas correspondentes na hora.

Perder também ensina: a tela de derrota mostra uma **Dica do mestre** — um conselho específico do rival (como segurar a defesa contra a Mordida da Cobra do Rafael ou se afastar do giratório do Diego), que muda a cada derrota contra ele — e um botão **Treinar no saco** que leva direto ao treino.

## Treino

O menu tem o botão **Treinar no saco**: no dojo, um saco de pancadas pendurado substitui o rival. Dá para praticar socos, chutes e o especial sem lutar — os golpes no saco carregam o medidor de especial, mostram números de dano e fazem o saco balançar. Sem timer e sem derrota: o HUD mostra o tempo de treino, os golpes, o maior combo e o dano da sessão, e o recorde do treino (golpes, melhor combo e dano total) fica salvo e aparece no menu.

## O jogo

- Luta 3D em terceira pessoa dentro de um dojo: piso de madeira, tatame, painéis shoji, lanternas e troféus
- Menu com escolha de rival: cada mestre tem seu golpe para aprender
- Rival com IA que se aproxima, ataca, defende e recua — cada rival com seu ritmo e seu especial
- Combo, números de dano, partículas de impacto e tremida de tela
- Tela de vitória que ensina o golpe do rival; o especial vira o golpe aprendido
- Faixa do jogador que evolui com as vitórias (azul → roxa → marrom → preta): a faixa muda no cinto e na bandana do lutador, no HUD, na linha do menu e nas barras dos cartões; a tela de vitória anuncia a faixa nova
- Medalhas do dojo: 8 conquistas com objetivos reais (primeira vitória, vencer os dois mestres, combo de 8, vencer com 75% ou mais de vida, 100 golpes e 500 de dano no saco, faixa preta, 10 vitórias) — painel no menu com selo n/8 e anúncio dourado na tela de fim de luta e no menu ao sair do treino
- Tela de derrota com dica do mestre (por rival, em rotação) e botão para treinar no saco
- Progresso salvo entre sessões (vitórias, golpes, especial equipado)
- Sons de impacto sintetizados no aparelho
- Tudo em português

## Jogar

Abra o `index.html` no navegador, ou jogue pela versão hospedada no Muse.

## Estado

Ciclo 13 (2026-12-09): pausa na luta — o botão "II" no topo da luta (ou Esc/P no teclado) congela tudo (timer, movimento, IA, ataques e animações) e abre o card de pausa com continuar, recomeçar ou sair; no treino também funciona, com os rótulos e o tempo do treino. Sair da luta volta ao menu sem contar vitória nem derrota e sem tocar no save; sair do treino guarda a sessão como o "Sair do treino" normal. Recomeçar zera a luta ou o treino. Nada de luta, IA, dano, HP, timer, temas, treino, seletor, medalhas ou áudio mudou. Ciclo 12 (2026-12-09): você não some mais na borda — em retrato (celular em pé) a câmera agora segue o ponto médio inteiro entre os dois lutadores e afasta o bastante para os dois caberem no quadro em qualquer posição do tatame; antes, encostado na borda, o jogador sumia da tela e continuava apanhando invisível (confirmado por inspeção no navegador). Em paisagem quase nada muda e o enquadramento do início da luta segue o mesmo. Nada de luta, IA, dano, HP, timer, temas, treino, seletor, medalhas ou áudio mudou. Ciclo 11 (2026-12-09): medalha do treino na hora — ao sair do saco, as medalhas conquistadas no treino (100 golpes e 500 de dano) aparecem numa caixa dourada no menu, com os nomes das medalhas; antes elas eram salvas em silêncio e o jogador só descobria abrindo o painel Medalhas. Sem medalha nova a caixa some, e o menu esconde o anúncio velho ao voltar de uma luta. Nada de luta, IA, dano, HP, timer, temas, treino, seletor, regras de medalha ou áudio mudou. Ciclo 10 (2026-12-09): tela de confronto (VS) antes da luta — tocar no card de um rival no menu agora abre a tela VS: você contra o mestre, com as faixas dos dois lados, a provocação dele (Diego: "O dojo é meu, garoto. Você não passa da minha faixa."; Rafael: "A cobra morde duas vezes — e você nem vai ver a primeira.") e o golpe em jogo ("Derrote-o para aprender" ou "Revanche" se o golpe já for seu); o botão Lutar começa a luta, Voltar volta ao menu, e Enter ou Espaço também começam a luta. A revanche pelo "Jogar de novo" continua indo direto para a luta. Nada de luta, IA, dano, HP, timer, temas, treino, seletor, medalhas ou áudio mudou. Ciclo 9 (2026-12-09): medalhas do dojo — 8 conquistas com objetivos reais (primeira vitória, caçador de mestres, combo de 8, vencer quase intacto, 100 golpes e 500 de dano no saco, faixa preta, 10 vitórias): o menu ganhou o botão Medalhas com selo de progresso n/8 e um painel com as 8 medalhas (dourada se conquistada, apagada com o objetivo se falta); a tela de fim de luta anuncia as medalhas novas numa caixa dourada; o save guarda as medalhas e o melhor combo, com migração de progresso antigo; o treino no saco também desbloqueia medalhas. Nada de luta, IA, dano, HP, timer, temas, treino, seletor ou áudio mudou. Ciclo 8 (2026-12-09): faixa do jogador evolui — cada vitória sobe a faixa (azul → roxa → marrom → preta): a faixa muda no cinto e na bandana do lutador 3D, no HUD, na linha do menu e nas barras dos cartões; a tela de vitória anuncia a faixa nova quando ela sobe, e saves antigos migram contando os rivais vencidos. Nada de luta, IA, temas, treino, seletor ou áudio mudou. Ciclo 7 (2026-12-09): dica do mestre na derrota — a tela de derrota agora ensina: cada rival tem 3 dicas (giratório do Diego, Mordida da Cobra do Rafael, treino no saco), mostradas em rotação a cada derrota contra ele, com o contador salvo no aparelho; um botão "Treinar no saco" na tela de derrota leva direto ao treino, e a vitória continua escondendo a dica e o botão. Nada de luta, IA, temas, treino, HUD ou áudio mudou. Ciclo 6 (2026-12-09): painel de novidades no menu — o botão "Novidades" (logo após "Treinar no saco", com selo dourado NOVO enquanto houver mudança não vista) abre o painel "O que mudou no dojo" com as melhorias reais dos ciclos 1–6, a mais recente primeiro; abrir marca como visto e o selo some, e o visto persiste entre sessões. Nada de luta, IA, temas, treino, save, HUD ou áudio mudou. Ciclo 5 (2026-12-09): treino com saco de pancadas — o menu ganhou o botão "Treinar no saco": um saco pendurado substitui o rival no dojo, balança com física de pêndulo a cada golpe e recebe socos, chutes e especiais com o mesmo dano, crítico, hitstop e tremida do combate; os golpes carregam o especial, o HUD mostra tempo de treino, golpes, maior combo e dano da sessão, e o recorde fica salvo e aparece no menu. Sem timer, sem derrota e sem IA no treino; luta, IA, HP e timer intactos. Ciclo 4 (2026-12-09): visual próprio por rival — cada mestre luta no seu dojo: escolher o Rafael transforma a arena no Dojo do Morro (noite fria com luz de lua azulada, piso tingido, borda do tatame vermelho-escura, poeira azulada e faixas GARRA/COBRA), e o Diego mantém o dojo quente de sempre (FORÇA/RESPEITO). Só cores e as faixas redesenhadas na troca — nenhuma luz ou mesh nova, sem custo de FPS. Ciclo 3 (2026-12-09): game feel do KO — o nocaute agora tem peso: câmera lenta de 0,9s, câmera que se aproxima do lutador caído, tremida mais forte, poeira do tatame e clarão dourado no golpe final, faíscas suspensas no ar e o anúncio "K.O.!" gigante e dourado (na derrota, "Você caiu!" segue normal). Ciclo 2 (2026-12-09): seletor de golpe especial equipado — as fichas dos golpes aprendidos no menu deixam o jogador escolher qual golpe vai no botão de especial (antes era sempre o último aprendido). Ciclo 1 (2026-12-09): segundo rival (Rafael "Cobra") + seleção de rival no menu + save de progressão. O jogo completo está em desenvolvimento contínuo: novos rivais, novos golpes para aprender e melhorias.
