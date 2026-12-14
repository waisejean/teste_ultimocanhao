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
