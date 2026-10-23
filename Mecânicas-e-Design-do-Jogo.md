Aura Farming — Mecânicas e Design do Jogo
1. Visão geral e conceito
Aura Farming é um jogo mobile de ritmo inspirado em Guitar Hero, com exatamente duas pistas. O jogador deve tocar o controle correspondente à pista no momento correto da música para acertar os quadrados (notas).

Cada fase possui uma música, uma duração e uma quantidade total de notas. Esses valores podem variar independentemente entre as fases.

O jogo utiliza o tema “Six Seven” / “67”. A recompensa especial “67” é concedida somente quando o jogador termina uma fase com 100% de acertos.

Plataforma-alvo: Android, com publicação na Google Play Store.
2. Mecânica principal
- O jogo possui exatamente duas pistas: esquerda e direita.
- Cada nota pertence a uma das duas pistas.
- O jogador deve tocar o controle correspondente dentro da janela de tolerância definida para a nota.
- Cada nota é contabilizada uma única vez como acerto ou erro.
- A barra de aura representa a porcentagem real de notas acertadas.
- Erros não removem acertos já registrados.
Cálculo da barra de aura: porcentagem de acertos = (notas acertadas / total de notas originais) × 100.

O preenchimento da barra sempre representa essa porcentagem real. As mudanças de cor indicam o desempenho e o risco de derrota, sem alterar a quantidade preenchida.
3. Sobrevivência, derrota e estrelas
3.1. Condição mínima de sobrevivência
- O jogador precisa acertar pelo menos 51% das notas para sobreviver à fase.
- Com pelo menos 51% de acertos ao final, o jogador sobrevive.
- Abaixo de 51%, ocorre Game Over e o jogador precisa tentar novamente.
- Se ficar matematicamente impossível alcançar os 51%, a fase termina imediatamente, sem esperar o fim da música.
3.2. Cálculo da derrota antecipada
Definições:
- N: quantidade total de notas originais previstas para a fase.
- A: quantidade de notas originais acertadas normalmente.
- R: quantidade de notas futuras ainda não resolvidas.
- M: mínimo de acertos necessários para sobreviver.
Cálculo do mínimo: M = teto(N × 0,51).

Sem bônus ativos, a derrota antecipada ocorre quando A + R < M. Notas já erradas não contam como oportunidades restantes.

Se a pontuação potencial for igual a M, o jogador ainda pode sobreviver, mas precisa acertar todas as oportunidades restantes. A fase continua.

Quando o escudo estiver ativo, o cálculo de derrota antecipada também deve considerar os acertos bônus que ainda podem ser obtidos nas notas restantes durante o período de proteção. Não se deve presumir que o escudo continuará ativo depois de expirar.
3.3. Sistema de estrelas
- 1 estrela: de 51% a menos de 65% de acertos. O jogador sobrevive à fase, mas a próxima fase não é desbloqueada.
- 2 estrelas: de 65% a menos de 100% de acertos. O jogador sobrevive e desbloqueia a próxima fase.
- 3 estrelas: exatamente 100% de acertos. Todas as notas originais foram acertadas e o jogador recebe a recompensa especial “67”.
A recompensa “67” aparece somente no final da música e somente quando todas as notas originais forem acertadas.

Os limites usam a porcentagem real de acertos das notas originais. O mínimo para sobreviver é arredondado para cima com a função teto.
4. Barra de aura e sistema de cores
4.1. Cores de desempenho
A cor-base da barra acompanha a porcentagem atual de acertos:
- 1% a 51%: amarelo.
- 52% a 64%: transição entre amarelo e verde.
- 65% a 90%: verde.
- 91% a 99%: transição entre verde e azul.
- 100%: azul.
Antes do primeiro acerto, quando a barra estiver vazia, poderá ser usada a cor-base amarela.
4.2. Cores de risco de derrota
Além de indicar o desempenho, a barra muda gradualmente de tonalidade para comunicar a redução das oportunidades de alcançar os 51% necessários para sobreviver.

O risco considera a margem de erros que ainda podem ocorrer sem tornar a sobrevivência matematicamente impossível, e não apenas a porcentagem atual de acertos.

Cálculo da margem: acertos válidos para sobrevivência + oportunidades futuras de acerto − mínimo de acertos.

O mínimo é M = teto(N × 0,51), em que N continua sendo o total original de notas da fase.

Estágios de cor do risco:
- Amarelo: ainda existe bastante margem para errar.
- Amarelo-alaranjado: a margem de erros está diminuindo.
- Alaranjado-avermelhado: restam poucas oportunidades de erro.
- Vermelho intenso: a margem chegou a zero; o jogador precisa acertar todas as oportunidades restantes para sobreviver. Qualquer erro que torne a meta impossível encerra a fase imediatamente.
Comportamento visual:
- A transição de cores deve ser gradual, não uma troca abrupta.
- A quantidade preenchida continua representando os acertos reais, sem os bônus do escudo.
- A tonalidade de risco se sobrepõe visualmente à cor-base de desempenho.
- A barra fica progressivamente mais vermelha conforme diminui a margem de erros toleráveis.
- O vermelho indica risco real de derrota, não apenas uma porcentagem baixa de acertos.
5. Mecânicas especiais: caveira e escudo
5.1. Caveira — perigo instantâneo
- Durante os intervalos entre notas, uma caveira poderá surgir aleatoriamente em qualquer uma das duas pistas.
- A caveira é um elemento de perigo, não uma nota comum.
- Se o jogador pressionar a pista enquanto a caveira estiver ativa nela, ocorre Game Over imediato.
- A caveira deve ter uma janela de presença definida para que o jogador consiga identificá-la e evitar tocá-la.
- A caveira não entra na contagem de notas da fase, nem na porcentagem de acertos ou erros.
- O surgimento da caveira não substitui nem altera as notas originais da fase.
- A frequência, duração visual e probabilidade de surgimento poderão ser ajustadas durante os testes de dificuldade.
5.2. Escudo — proteção e acertos bônus
- Um escudo poderá surgir aleatoriamente em uma das duas pistas, nos intervalos entre notas.
- Ao tocar corretamente o escudo, o jogador ativa um efeito com duração de 10 segundos.
- Enquanto o efeito estiver ativo, o jogador fica imune à caveira. Tocar uma caveira durante esse período não causa Game Over.
- Durante os 10 segundos de proteção, cada nota comum acertada vale 3 acertos para o cálculo de sobrevivência: o acerto normal mais 2 acertos bônus.
- O escudo não altera a quantidade original de notas da fase nem cria novas notas.
- O efeito termina automaticamente após 10 segundos. Depois disso, as caveiras voltam a causar Game Over se forem tocadas.
- O escudo não é contado como nota acertada e não entra no total de notas, na porcentagem de acertos ou na recompensa “67”.
- Ao pausar o jogo, o temporizador do escudo também fica pausado.
5.3. Separação entre notas originais e acertos bônus
A quantidade total de notas usada para calcular as porcentagens e a meta mínima de sobrevivência permanece fixa, conforme definida para cada fase. A quantidade de notas pode variar de fase para fase. Os acertos bônus do escudo são usados somente para o cálculo de sobrevivência e da derrota antecipada.

O jogo deve manter estes contadores separados:
- Total de notas originais (N): quantidade de notas comuns previstas para a fase.
- Notas acertadas normalmente (A): notas originais acertadas pelo jogador.
- Notas erradas (E): notas originais perdidas ou erradas.
- Acertos bônus (B): cada nota acertada com o escudo ativo concede 2 acertos bônus além do acerto normal.
- Acertos válidos para sobrevivência (S): S = A + B.
O mínimo para sobreviver continua sendo M = teto(N × 0,51). O valor de N nunca aumenta por causa do escudo.

Exemplo ilustrativo: em uma fase com 100 notas originais, o mínimo para sobreviver é 51. Se o jogador acertar 5 notas com o escudo ativo, elas contam como 15 acertos para sobrevivência: 5 acertos normais + 10 bônus. A meta continua sendo 51, não 58. O número 100 é apenas um exemplo; a regra vale para qualquer quantidade de notas definida na fase.
5.4. Porcentagens, estrelas e recompensa
- A porcentagem real de acertos é (notas acertadas normalmente / total de notas originais) × 100.
- A porcentagem de erros também usa o total original de notas.
- Os acertos bônus do escudo não aumentam a porcentagem exibida na barra de aura.
- A classificação por estrelas continua baseada na porcentagem real de notas originais acertadas.
- A recompensa “67” continua exclusiva de uma fase com 100% das notas originais acertadas.
- O escudo pode ajudar o jogador a sobreviver, mas não concede estrelas ou recompensa por acertos que não ocorreram.
6. Estrutura de telas e navegação
O jogo terá quatro telas principais. Os créditos serão exibidos em um aviso sobre a Home Page e não constituirão uma tela separada.
6.1. Tela 1 — Home Page / Menu principal
Tela inicial com três opções principais:

Play
- Se houver progresso salvo, inicia a última fase registrada pelo jogador.
- Se não houver progresso salvo, inicia a fase de nível 1.
Lista de músicas
- Abre a tela que apresenta todas as músicas/fases disponíveis.
Créditos
- Exibe um aviso com os nomes dos estúdios e responsáveis pelo jogo.
- O aviso aparece sobre a própria Home Page, sem abrir outra tela.
- Ao fechar o aviso, o jogador retorna à Home Page.
6.2. Tela 2 — Lista de músicas
Apresenta todas as músicas/fases disponíveis e indica quais estão desbloqueadas ou bloqueadas.

Regras de desbloqueio:
- Inicialmente, somente o nível 1 estará desbloqueado.
- Para desbloquear o nível 2, é necessário conquistar pelo menos 2 estrelas no nível 1.
- Para desbloquear o nível 3, é necessário conquistar pelo menos 2 estrelas no nível 2.
- A mesma regra se aplica aos níveis seguintes: é necessário conquistar pelo menos 2 estrelas na fase anterior.
Comportamento dos itens:
- Fases desbloqueadas podem ser selecionadas para iniciar a música.
- Fases bloqueadas não podem ser iniciadas.
- Ao pressionar uma fase bloqueada, seu ícone fica avermelhado como indicação visual de bloqueio, sem iniciar a fase.
Botão Voltar: retorna à Home Page.
6.3. Tela 3 — Gameplay / Fase
A tela da partida contém:
- Duas pistas.
- Quadrados/notas em queda.
- Controles para as pistas.
- Barra de aura com as cores de desempenho e risco.
- Controle de pausa.
- Caveiras e escudos, quando surgirem.
- Indicador visual do escudo ativo e do tempo restante de proteção.
Pausa
- O jogador pode pausar a música e o gameplay.
- Durante a pausa, a partida e o avanço das notas ficam suspensos.
- Deve haver uma opção para retomar a partida e outra para retornar ao menu principal.
- Ao retornar ao menu durante uma fase, a partida atual é interrompida.
- A necessidade de confirmação antes de abandonar a fase poderá ser definida posteriormente.
Resposta tátil
- Quando o jogador acerta uma nota, o celular deve emitir uma vibração leve e breve.
- A vibração ocorre no acerto confirmado, não apenas quando o jogador toca na tela.
- A intensidade e a duração poderão ser ajustadas em testes com dispositivos reais.
6.4. Tela 4 — Resultado da fase
Aparece após a conclusão ou derrota na fase.

Informações apresentadas:
- Quantidade total de notas originais.
- Quantidade de notas acertadas normalmente.
- Quantidade de notas erradas.
- Porcentagem de acertos e de erros.
- Porcentagem de acurácia.
- Porcentagem final da barra de aura.
- Quantidade de estrelas conquistadas.
- Estado da fase: concluída, perdida ou perfeita.
- Recompensa especial “67”, somente quando houver 100% de acertos nas notas originais.
Cálculos:
- Porcentagem de acertos = (acertos normais / total de notas originais) × 100.
- Porcentagem de erros = (erros / total de notas originais) × 100.
Se a acurácia for calculada como acertos divididos pelo total de notas, terá o mesmo valor da porcentagem de acertos.

Botão Próximo
- Disponível quando o jogador conquistar pelo menos 2 estrelas.
- Direciona para a próxima fase desbloqueada.
- Não permite avançar quando os requisitos de desbloqueio não tiverem sido cumpridos.
Botão Lista de músicas: retorna à lista para consultar e selecionar as fases disponíveis.

Se o jogador conquistar apenas 1 estrela ou sofrer Game Over, não poderá avançar para a próxima fase. Poderá voltar à lista e tentar novamente.
7. Identidade visual
- Fonte: Kanit.
- Cores: #56D0E1, #90FFA8, #F66163, #AC8AC5 e #7A90FF.
8. Publicação e conteúdo
- O jogo tem como plataforma-alvo Android e publicação na Google Play Store.
- Usar músicas próprias, licenciadas ou royalty-free.
- Preparar política de privacidade, classificação etária, ícones e screenshots.