# Último Canhão — estratégia de vitória
Atualização: 2026-12-14. Análise estática; não homologada em partida completa.

## Objetivo
Vencer e permanecer vivo até o encerramento da turnê. Vitória em dupla é secundária. Não recriar nem modificar o jogo.

## Fontes
Arquivos originais na pasta de recursos do repositório: motor.js.download, conteudo-tributo.js.download, capital.js.download, aliado.js.download, tela.js.download, turne.js.download. Conferir variantes e versão ao vivo antes de recomendar.

## Motor
Teste: clamp(0,5 + 0,1*(atributo efetivo - dificuldade) + bônus + ajuste + preparo na arena, 0,05, 0,93). Ajuste oculto ±10 p.p. Saúde <40: -2 atributo; água <30: -2; comida <30: -1.
Preparo: clamp((pat-50)*0,004+(saberes.length-2)*0,07+((nota||6)-7)*0,02+coerente*0,08+aliado*0,04+descansado*0,06+mentorRespeita*0,05,-0,4,0,2)-0,54+corpo+vantagem. Setor 1 +0,095; 2 +0,03; 4 +0,012; idade 18 +0,05. Máximo setor 1/18: -0,195.
Estado salvo: localStorage.getItem('ultimocanhao.partida'). Chrome: copy(localStorage.getItem('ultimocanhao.partida')). Motor original window.Motor.criarMotor(window.ConteudoTributo). Simulação em cópias ainda não validada; não executar código não verificado na tentativa definitiva.

## Configuração preliminar
Setor 1, 18 anos, médio: FOR7 AGI3 SOB4 FUR3 CAR5, pat24. Pequeno reduz consumo a 0,8, FOR-1 FUR+1; grande consumo 1,3 FOR+2 AGI-1 FUR-2. Setores 2 e 4 alternativas; superioridade não comprovada.
Motivação voltar para casa: AGI+1; proteger CAR+1 e condição dupla; recado pat+5. Voluntariado carreirista pat+5 ou +12 e flag de presentes.
Treinos variáveis: priorizar atributo + saber, especialmente armadilhas, água, medicina, terreno, jogos.

## Preparação: conclusões novas
Avaliação segura: nota 2+floor((base+r*4)*0,7); base melhor atributo físico ou média do atributo solicitado e melhor físico. Idade 12–13 reduz 2, 14 reduz 1; nota limitada 1–12. Pat=(nota-6)*5. Nota>=10 marca personagem. Ousada testa atributo 8, nota 11 ou 3, sempre afronta e marcado. Discreta nota 4–5 e escondido. Preferir segura, nota 9 desejável, não garantida.
Desfile: simpático +10 pat; letal +7; romântico +12 e parPerto; misterioso +5 e FUR+1.
Entrevistas: CAR dificuldade 4 bônus 0,1; sucesso +10 pat, falha +2. Voluntário pode responder que se ofereceu, +6 e mantém persona. Fechamento: pelo menos 3 das 4 manifestações (desfile e respostas) no estilo final dá +18 pat e coerente=1; caso contrário, 3 ou mais estilos distintos dá -15 e coerente=-1. Coerência altera preparo bruto ±0,08, sujeito ao teto. Roteiro simpático: sorrir, dizer que se ofereceu, contar da irmã, prometer show. Total bruto +40 a +64 pat. Romântico pode render mais e favorecer aliado do setor.
Véspera: dormir AGI+1 e descansado (+0,06 preparo bruto); espiar FUR5, sucesso saber rival, falha marcado e pat-3; terraço lealdade+1 ou pat+3 sem aliado. Dormir é padrão, não regra absoluta.
Plataforma: observar aprende terreno; posicionar ativa arrancada; saltar antes do gongo mata. Gongo centro: teste atributo da arena dificuldade 6, bônus +0,15 com arrancada ou -0,1 sem; sucesso faca/mochila/lança pat+12. Falha testa FOR6; sucesso faca, dano35, pat+8; falha morte. Meio: AGI4 (+0,15 com arrancada), sucesso mochila/faca, falha mochila e dano25. Fugir: pat-6, sem equipamento, sem teste. Meio é preferência preliminar.

## Arena
Aliança como vantagem: apoio final, cura +14 se saúde<80, água +18 se água<80, vigia +4 saúde, luta bônus manobras. Ferimento suspende ajuda diária. Lealdade>=3 permite apoio final garantido.
Consumo diário a partir dia2: água round(27*porte*gastoArena), comida round(18*porte). Água zero dano30, comida zero dano15; ambas >50 cura6. Eventos abastecimento quando <=55, água prioritária.
Presentes: pat>=25, necessidade, chance (pat-dia*3+mentorRespeita*15+voluntario*12)/100; custo 14+8*presentes anteriores. Água zero prioridade; cura35 se saúde<=55; água/comida +55 se <=35.
Suprimentos favoritos: armadilhas ou jogos garante explosão, +18 pat, baixa e favoritosFracos.
Banquete: FUR6 com discrição; falha dano45 mas bolsa se sobreviver. Bolsa cura35, água/comida60, remédio, lança. Combate FOR8 ou 6 com lança; falha mata se FOR bruta<7, senão dano60. Não ir: pat-8, rivalForte, duas baixas.
Cerco original: armadilhas garante preparado; sem saber SOB7. Medicina/remédio cura30, sem ambos cura5. Iniciativa garantida custa10 água.
Duelo: apoio +0,2, iniciativa +0,08, favoritosFracos +0,1, rivalForte -0,15, marcado -0,05, promessa +0,05, lança +0,12 ou sem faca/lança -0,15. Normal FOR/AGI9 bônus -0,05; preparado AGI6 +0,05; rival conhecido e condição válida AGI6 +0,1. Apelo exige pat>=85 e CAR7, falha fatal, sucesso individual. Comparar todas as opções.
Dupla: aliado, apoio, proteger ou jurou, pat>=85, vitória duelo. Sentar ao lado do aliado em doisVivos: sucesso dupla, falha vitória individual. Não é prioridade.

## Pós-arena
Agradecer à Cidadela na coroação. Obedecer na turnê reduz vigia em 1 sem teste; desafiar vigia+2 faisca+2 pat-4; meio-termo CAR5. Todos os quatro finais consultados registram venceu:true. Obediência conduz Vitrine, família segura.

## Protocolo
Identificar cena/variante e ordem real; conferir todas as opções, testes, bônus, falhas, morte imediata/transição, efeitos futuros. Maximizar vitória global. Não confundir chance de sucesso local com sobrevivência. Explicitar incertezas.

## Erros e pendências
Aurel II: Um estalo causou dano45 após recomendação; apelo final matou, recomendado sem comparar alternativas. Não repetir.
Pendentes: mentor, variantes de arenas e eventos fatais, validação do estado/sorteios, comparação inicial experimental. Não prometer vitória garantida. Roteiro e preferências não homologados.

## Auditoria adicional — mentor, arenas e riscos
Trem oferece uma opção de cada grupo aprender/mostrar/cuidar. Mostrar ativa mentorRespeita em sucesso: FOR4 (pat+10 FOR+1; falha pat-4), FUR4 (pat+8 FUR+1; falha pat-3), CAR4 (pat+14; falha pat-3), AGI4 (pat+8 AGI+1; falha dano5), SOB4 (plantas pat+6; falha dano5). Respeito acrescenta 0,05 ao preparo bruto e 15 p.p. aos presentes. Com configuração inicial 1/18/médio, chances-base respectivamente 80/40/60/40/50%, antes de ajustes e escolhas anteriores. Aprender e cuidar oferecem ganhos garantidos; comparar variante concreta. Comer tudo dá FOR+1 SOB+1; caminhar sem ser notado FUR+1 AGI+1; treinar sorriso CAR+2.
Arenas e atributo do gongo central: floresta AGI, serra FOR, mangue FUR, ilha AGI, ruínas FOR, cânion AGI, deserto FOR. Deserto gastoAgua 1,05 e alivio 0,07 em opções genéricas que aplicam esse bônus; não generalizar a todos os testes.
Mortes certas nas cenas originais: saltar antes do gongo; subir ao ponto alto no incêndio; atacar três favoritos adormecidos sozinho; correr à pilha minada; atravessar névoa prendendo respiração; comer livremente no pomar perfeito; correr até voz imitada; entregar vitória ao aliado. Bagas escuras sem plantas: 60% morte direta.
Conhecimentos determinísticos nas cenas originais: fogo permite vala no incêndio (pat+8) e fumaça na represália; jogos permite subir encosta na névoa (pat+6); armadilhas permite laços (comida+70); plantas permite bagas (comida+60) e testar pomar (pat+8 comida+25); medicina permite curativo em ferido (pat+14, divida), que pode ser resgatada em noiteRuido (cura25 comida40, consome divida). Sem divida, perguntar quem está aí causa dano45 garantido. NoiteRuido original: não respirar FUR5 com discricao+0,55, falha dano40; atacar FOR5 com faca ou FOR8 sem, falha dano55. Não confundir variantes de título com esta cena sem conferir.
NoiteVigia: dormir primeiro cura18 e lealdade+1 garantidos salvo lealdade<2 e vivos<=12, quando ocorre traição com teste AGI6, dano30 ou morte. Vigiar custa8 saúde e dá lealdade+1. Ir embora pat-10.
Ferido: matar e pegar mochila é mecanicamente garantido, comida+50 água+30, baixa, pat+12 se letal ou -8 caso contrário; curativo com medicina oferece dívida futura. Resgate: seguir andando evita dano, pat-8 e baixa (CAR-1 se proteger). Suprimentos sem saber: ignorar evita perda de patrocínio. Preferências dependem do estado.
Auditoria parcial: ainda falta catálogo completo das variantes e validação prática do RNG. Não afirmar que escolhas originais valem para toda variante.

## Variantes e previsão de escolhas
motor.js confirma RNG determinístico guardado em rng, ajuste fixo por semente/cena/índice e ordenação de opções por marca. cenaAtual retorna id, titulo, texto, opcoes com i, rotulo, detalhe. escolher recebe índice interno i, não número visual. continuar executa transição, inclusive consumo e presentes. fim.venceu distingue vitória final e morte; flags.venceu indica vitória na arena. variantes.js descreve cinco alternativas narrativas por grupo, com regras vinculadas à posição interna; conferir montadores em conteudo-tributo.js, não memorizar posição visual. A previsão de uma cena não prova vitória global. Script abaixo usa motor original em cópias JSON, não grava estado nem clica; revisão estática apenas, requer validação em partida descartável e versão compatível. Não usar se globals indisponíveis.
```js
(() => {
  const chave = 'ultimocanhao.partida';
  const original = localStorage.getItem(chave);
  if (!original) throw Error('Partida não encontrada');
  const s = JSON.parse(original);
  if (s.versao !== 7 || s.papel !== 'tributo' || s.fim || s.resultado !== null) throw Error('Estado incompatível ou cena já decidida');
  const motor = window.Motor.criarMotor(window.ConteudoTributo);
  const cena = motor.cenaAtual(s);
  const resultados = cena.opcoes.map((o,n) => {
    const copia = JSON.parse(original);
    motor.escolher(copia,o.i);
    const resultado = copia.resultado;
    if (resultado === null) throw Error('Escolha não processada');
    motor.continuar(copia);
    return {opcao:n+1, indice:o.i, escolha:o.rotulo, resultado,
      saude:copia.saude, agua:copia.agua, comida:copia.comida,
      patrocinio:copia.patrocinio, itens:copia.itens, saberes:copia.saberes,
      attrs:copia.attrs, aliado:copia.aliado, flags:copia.flags,
      vivos:copia.vivos, dia:copia.dia, fim:copia.fim, proxima:copia.cena,
      avisos:copia.avisos};
  });
  if (localStorage.getItem(chave) !== original) throw Error('Estado salvo mudou');
  console.log(JSON.stringify({cena:cena.titulo,resultados},null,2));
})();
```

## Preparação operacional da tentativa definitiva
Reconfirmados bônus positivos do duelo: apoio 20, lança 12, favoritosFracos 10, iniciativa 8, promessa 5 p.p., total bruto 55. Aliança útil mesmo para vitória individual. Preferência preliminar água/cura, condicionada a lealdade e benefícios concretos; não comprovada como ótima.
Não prolongar auditoria indefinidamente. Antes da tentativa definitiva, usar partida descartável para três verificações: (1) globals Motor.criarMotor e ConteudoTributo, estado salvo versão 7 e cena não decidida; (2) previsão de escolha e comparação com resultado real; (3) comparação após continuar, incluindo transição e confirmação de que consulta não grava estado. Se passar, iniciar tentativa definitiva, usando motor original em cópias e análise estratégica de consequências futuras. Não garantir vitória global. Diagnóstico inicial somente leitura: consultar localStorage.getItem('ultimocanhao.partida'), versão, cena, rng, resultado e disponibilidade dos globals. Aguardando teste do usuário; nenhuma validação ao vivo realizada.

## Homologação prática — 2026-12-14
Aprovada em escopo básico. Usuário confirmou globals disponíveis, versão 7, cena pre_1_2, rng -1081799514. Consulta das três escolhas retornou partidaIntacta true. Opção 3 da Festa da véspera prevista e confirmada visualmente: saber jogos, FOR7 AGI3 SOB4 FUR3 CAR5, saúde100 pat24, texto correspondente. Transição prevista para colheita / Diante do palco e confirmada pela consulta seguinte. Voluntariado opção visual 2: previsão falha AGI chance35, pat29 saúde100 rng749766299 fim null; todos confirmados pelo estado real. Campo resultado real null (compatível com transição já realizada, não confirmada nessa última consulta); texto dessa escolha não validado. Não houve validação de consumo diário, presentes ou trajetória completa. Liberada tentativa definitiva com consulta de alternativas em cópias do estado e comparação estratégica. Configuração inicial recomendada setor1 idade18 porte médio; não comprovada ótima. Nenhuma garantia de vitória global.
