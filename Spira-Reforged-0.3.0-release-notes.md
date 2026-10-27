# Spira Reforged: character kits, expanded grids and endgame encounters

## English

The next content update adds learned passives, exclusive character actions and new battle effects, with lessons in both Standard and Expert Sphere Grids. It also revises Dark Anima, the Dark Yojimbo gauntlet and equipment interactions. Prepared as beta 0.3.0; the release date remains unassigned.

### Highlights

- 24 learned passive mechanics, developed through 44 passive nodes, join 17 exclusive character actions. Standard and Expert both receive the corresponding Grid lessons.
- Character actions gain 15 custom visual effects and 22 new sounds, while Yuna gains a late-grid Holy specialization.
- Dark Anima's Echoes determine when Regen becomes available, and Dark Yojimbo gains a sustained five-duel gauntlet.

### New

- Tidus learns Time Trip and Crackdown, alongside Momentum, Combat Rhythm and Finisher. Momentum has three learned levels; the other two passives have one each.
- Yuna learns Magical Masque and Moogle Jolt, with Purifying Heal, Invigorating Pray and Summoner Bond at one, three and five levels. Holy Attunement, Sacred Insight and Radiant Prayer add three distinct final-route passives.
- Lulu learns Black Sky and Moogle Beam, with Piercing Magic, Continuous Focus and four levels of Elemental Efficiency.
- Wakka learns Table-turner, Unhinge, Anti-Aircraft, Demon Muzzle and Enchanted Ammo. His passives are three levels of Wing Hunter, Persistent Statuses and Exploit Weakness.
- Auron learns Darkness, Fingersnap and Dismissal, with four levels of Parry, plus Iaijutsu and Riposte.
- Rikku learns Dismantler, with Elementalist, Physicist and three levels of Catalyst.
- Kimahri gains Assimilation, Ronso Instinct and three levels of Elemental Adaptation. A successful normal Lancet that actually drains Ultima Buster teaches Annihilator; draining Jormungand teaches Heaven's Cataract. Each lesson grants its normal and Overdrive versions together.
- Lulu's Drainga, Osmosega and Biora, and Yuna's six additional elemental Nul spells now have teaching nodes in both grids. Learning them still requires the appropriate native activation; installing the update does not grant them automatically.
- Learning Aero, Aerora or Aeroga also unlocks Lulu's matching Fury version without extra Grid nodes. With Fury growth enabled, actual hits add 2%, 4% or 6% Wind damage for the rest of the battle. All three tiers now use the Wind Fury effect with Aero sound.
- The new visual and sound set covers Time Trip, Crackdown, Magical Masque, Moogle Jolt, Black Sky, Moogle Beam, Wakka's specialist actions, Auron's new attacks and both learned Blue Magic techniques. Enchanted Ammo and Dismantler keep their existing animations.
- The reworked Dark Aeon encounters include companion mechanics around Valefor's feathers, Ifrit's braziers, Ixion's rods, Shiva's prisms, Bahamut's captives and Anima's Memories, alongside Yojimbo's staged duels. The matching encounter option and content are required.
- Dark Aeon MP Erosion can temporarily reduce usable MP capacity in 25-percentage-point layers, up to 100%. Eligible landed offensive skills roll a 25% application chance once per target and spell segment, rather than per hit. Layers survive KO and reserve changes until the battle ends; ending the battle does not refund spent MP.

### Improvements

- Passives are spread along each character's route through side branches and existing route locks, instead of one crowded cluster. The layout does not add a separate Key Sphere cost to every branch.
- New lessons are appended without moving existing nodes or erasing learned progress. Empty connectors and opened mod locks can retain player-created attribute nodes and their activation marks; skill and passive identities remain protected.
- Round passive icons distinguish active and inactive nodes, and the activation message names the learned passive.
- Status shows learned levels and their current/next benefits. Battle indicators show preparations, elemental adaptation, channeling and remaining uses, including the Dark Yojimbo card's vow counter.
- A whole action earns at most one ordinary passive grant. Multi-hit attacks, area spells, Fury and Doublecast do not multiply those grants, and automatic reactions do not start passive loops.
- New names, short battle help and Grid teaching messages are provided in all nine supported text languages.

### Balance

- Time Trip is usable once per battle and opens two own physical offensive actions, each paying its ordinary cost. Overdrives do not use that window.
- Magical Masque costs 40 base MP to begin and 20 to maintain before applicable pricing modifiers. Maintenance occupies Yuna's action; another action, incapacity or leaving the field ends the channel. It protects against eligible magical HP damage, not status effects, MP loss or mandatory boss finishers.
- Moogle Jolt restores 25% maximum MP to a different living ally, twice per battle. Invalid or full targets consume neither MP nor a use; a living Zombie can receive the MP without having Zombie removed.
- Black Sky distributes ten neutral magical impacts. Moogle Beam uses ordinary Magic damage and is configured to ignore 75% Magic Defense, adding to compatible penetration up to 100%. Some Doublecast cases remain affected by the issue below.
- Yuna's Holy Attunement adds 25% magical Holy damage. Sacred Insight makes her Holy magic ignore 25% Magic Defense. Radiant Prayer restores 3% maximum MP to living active allies once per damaging Holy magic action. Their nodes sit after an existing late Lv. 4 lock.
- Heaven's Cataract reduces Defense and Magic Defense by 25% for three target turns when damage lands and the target does not resist. Dark Aeon bodies resist those Break-based reductions; its bonus must not be assumed against them.
- Iaijutsu can be armed by completed Defend, Guard, Sentinel or Sentinel++, and holds one +40% charge for Auron's next own physical action. While charged, an enemy physical action that damages Auron has a 25% chance to trigger a counter that spends the charge. Riposte is its own response and can add to weapon/Tarot counters.
- Sentinel++ adds Regen alongside its protection and speed buffs. Its stance halves eligible magical HP damage after Shell and keeps native Sentinel physical protection, with a dedicated crimson-and-gold cast effect and sound.
- Each paid Darkness use costs 12.5% of Auron's battle-start maximum HP and lowers his maximum by the same amount for that battle. That reduction remains through KO and revival, then resets next battle. Darkness cannot pay a lethal HP fee and does not feed Vampirism.
- Eligible offensive magic can exceed 99,999 damage, up to 999,999, with the corresponding magical limit option and Break Damage Limit. A vulnerability is not required; ordinary damage calculation still determines the result.
- Dark Anima cannot gain Regen before her Echoes appear or while either is still alive. Once both are out of combat, she can use its existing full strength. A surviving Memory can instead be consumed to protect her from a lethal hit and increase her damage for that encounter.
- Dark Yojimbo's five duels begin with an ambush, empty party and aeon Overdrive gauges and Haste for Yojimbo and his Echoes. Echoes punish repeated hits, KO increases pressure and the cave save sphere is blocked during the active sequence. The block ends on final victory, reset/load or leaving the cave.

### Fixes

- Dark Anima no longer rejects magical damage as Immune. She retains Holy weakness and absorption of Fire, Ice, Thunder, Water and Darkness.
- The original Dark Anima encounter requests continued Mt. Gagazet field music instead of the ordinary battle-theme transition. Audible continuity and the post-victory transition still need final in-game confirmation.
- Dark Bahamut's captive transformations continue to progress while battle input is held, and retain their models correctly through transformation and cancellation.
- The matching Tarot reward can be recovered from existing saves that already completed native Ultima Weapon or Omega Weapon progression. Forced encounters do not create unearned progression rewards.
- Every Tarot card with Break HP Limit also grants Break MP Limit, including matching descriptions. This raises the permitted ceiling without restoring MP.
- Warden's Oath gains an Apex effect, and equipment HP bonuses can apply above the former 99,999 clamp when the character has sufficient underlying HP. Reaching a higher ceiling does not grant free HP.
- Test-only Fire absorption and duplicate equipment recipes are removed from customization, while already owned gear and refinements are preserved.
- Vampirism causes the appropriate HP loss instead of healing a Zombie user. Once-per-battle survival handling and the learned battle-command initialization receive corrections.
- Corrected high-HP equipment recalculation on save load, six-digit battle HP placement and Dark Aeon queue tracking after KO. Passive Status pages keep readable text and separate Kimahri's Blue Magic from his passives.

### Known limitations

- The learned expansion starts off and needs a restart after its startup setting changes. Install the corresponding Hooks runtime and Spira Reforged grid, text, icons and effects as a matching set. The content version is 0.3.0 beta; final distribution is pending.
- Moogle Beam can still miss its Magic Defense penetration in some Doublecast cases; that separate issue is not fixed by the switching repair.
- The aura may briefly stutter when it first loads. Final live acceptance of the new pages, mouse gestures, six-digit HP and complete Dark Aeon sequences remains pending.
- A boss Overdrive canceled during a closed-admission interval can still repeat; part of target control remains outside these queue corrections.

# Spira Reforged: kits de personagens, grades ampliadas e encontros finais

## Português (Brasil)

A próxima atualização adiciona passivas aprendidas, ações exclusivas e novos efeitos de batalha, com lições nas grades Padrão e Expert. Também revisa Dark Anima, a sequência do Dark Yojimbo e interações de equipamentos. Preparado como beta 0.3.0; a data de lançamento permanece sem definição.

### Destaques

- 24 mecânicas de passivas aprendidas, desenvolvidas em 44 nós de passiva, acompanham 17 ações exclusivas de personagens. As grades Padrão e Expert recebem as lições correspondentes.
- As ações dos personagens ganham 15 efeitos visuais próprios e 22 sons novos, e Yuna ganha especialização em Sagrado no fim da rota.
- Os Ecos da Dark Anima determinam quando o Regen fica disponível, e Dark Yojimbo ganha uma sequência contínua de cinco duelos.

### Novidades

- Tidus aprende Salto temporal e Ruptura, junto de Ímpeto, Ritmo de combate e Finalização. Ímpeto tem três níveis aprendidos; as outras duas passivas têm um cada.
- Yuna aprende Máscara mágica e Impulso Mog, com Cura purificadora, Prece revigorante e Vínculo da invocadora em um, três e cinco níveis. Sintonia sagrada, Percepção sagrada e Prece radiante acrescentam três passivas distintas no fim da rota.
- Lulu aprende Céu negro e Raio Mog, com Magia perfurante, Concentração contínua e quatro níveis de Aproveitamento elemental.
- Wakka aprende Virada de jogo, Desarticular, Antiaéreo, Mordaça demoníaca e Munição encantada. Suas passivas são três níveis de Caçador de alados, Status persistentes e Explorar debilidades.
- Auron aprende Escuridão, Estalo e Interrupção, com quatro níveis de Aparo, além de Iaijutsu e Riposta.
- Rikku aprende Desmantelar, com Elementalista, Fisicalista e três níveis de Catalisadora.
- Kimahri ganha Assimilação, Instinto Ronso e três níveis de Adaptação elemental. Um Lancet normal bem-sucedido que realmente drena Ultima Buster ensina Aniquilador; drenar Jormungand ensina Catarata celeste. Cada lição concede juntas as versões normal e de Overdrive.
- Drainga, Osmosega e Biora da Lulu e as seis magias Nul elementais adicionais da Yuna agora têm nós de aprendizado nas duas grades. Aprendê-las ainda exige a ativação nativa apropriada; instalar a atualização não as concede automaticamente.
- Aprender Aero, Aero+ ou Aero++ também libera a Fúria correspondente da Lulu sem nós adicionais. Com o fortalecimento da Fúria ativado, os acertos efetivos acrescentam 2%, 4% ou 6% de dano de Vento até o fim da batalha. Os três níveis agora usam o efeito de Fúria de Vento com som de Aero.
- O conjunto novo de visuais e sons cobre Salto temporal, Ruptura, Máscara mágica, Impulso Mog, Céu negro, Raio Mog, ações especialistas do Wakka, ataques novos do Auron e as duas técnicas aprendidas de Magia Azul. Munição encantada e Desmantelar mantêm suas animações existentes.
- Os encontros refeitos de Dark Aeons incluem mecânicas de companheiros com penas do Valefor, braseiros do Ifrit, postes do Ixion, prismas da Shiva, cativos do Bahamut e Memórias da Anima, além dos duelos em etapas do Yojimbo. Exigem a opção de encontros e o conteúdo correspondentes.
- A Erosão de MP dos Dark Aeons pode reduzir temporariamente a capacidade de MP utilizável em camadas de 25 pontos percentuais, até 100%. Habilidades ofensivas válidas que acertam têm 25% de chance de aplicar uma camada por alvo e segmento de magia, em vez de por impacto. As camadas persistem após KO e trocas para a reserva até o fim da batalha; terminar a luta não devolve o MP gasto.

### Melhorias

- As passivas ficam distribuídas pela rota de cada personagem em desvios e travas já existentes, em vez de um único conjunto apertado. O desenho não acrescenta um custo separado de Esfera-Chave a cada desvio.
- As lições novas são acrescentadas sem mover os nós existentes nem apagar o progresso aprendido. Conectores vazios e travas abertas do mod preservam nós de atributos criados pelo jogador e suas marcas de ativação; identidades de habilidades e passivas continuam protegidas.
- Ícones redondos de passiva distinguem nós ativos e inativos, e a mensagem de ativação informa o nome da passiva aprendida.
- O Status mostra níveis aprendidos e seus benefícios atuais/próximos. Indicadores na batalha mostram preparações, adaptação elemental, canalização e usos restantes, incluindo o contador de juramentos da carta do Dark Yojimbo.
- Uma ação inteira concede no máximo um ganho normal de passiva. Multi-hit, magias em área, Fúria e Doublecast não multiplicam esses ganhos, e reações automáticas não iniciam ciclos de passivas.
- Nomes novos, ajudas curtas de batalha e mensagens de aprendizado da Grade são fornecidos nos nove idiomas de texto suportados.

### Balanceamento

- Salto temporal pode ser usado uma vez por batalha e abre duas ações físicas ofensivas próprias, cada uma pagando seu custo normal. Overdrives ficam fora dessa janela.
- Máscara mágica custa 40 MP de base para começar e 20 para manter antes dos modificadores de custo aplicáveis. A manutenção ocupa a ação da Yuna; outra ação, incapacidade ou saída de campo encerra a canalização. Protege contra dano mágico de HP elegível, sem bloquear status, perda de MP ou golpes finais obrigatórios dos chefes.
- Impulso Mog recupera 25% do MP máximo de outro aliado vivo, duas vezes por batalha. Alvos inválidos ou com MP cheio não consomem MP nem utilização; um Zumbi vivo recebe o MP sem ter Zumbi removido.
- Céu negro distribui dez impactos mágicos neutros. Raio Mog usa dano Mágico comum e está configurado para ignorar 75% da Defesa Mágica, somando com penetrações compatíveis até 100%. Alguns casos de Doublecast continuam afetados pelo problema abaixo.
- Sintonia sagrada da Yuna acrescenta 25% de dano mágico Sagrado. Percepção sagrada faz sua magia Sagrada ignorar 25% da Defesa Mágica. Prece radiante recupera 3% do MP máximo dos aliados vivos em campo uma vez por ação de magia Sagrada com dano. Seus nós ficam depois de uma trava Nv. 4 já existente no fim da rota.
- Catarata celeste reduz Defesa e Defesa Mágica em 25% por três turnos do alvo quando causa dano e o alvo não resiste. Os corpos dos Dark Aeons resistem a essas reduções baseadas em Break; não se deve contar com o bônus contra eles.
- Iaijutsu pode ser armado por Defender, Guarda, Sentinela ou Sentinela++ concluídos, e mantém uma carga de +40% para a próxima ação física própria do Auron. Com a carga pronta, uma ação física inimiga que causa dano no Auron tem 25% de chance de provocar um contra-ataque que gasta a carga. Riposta é uma resposta própria e pode somar aos contra-ataques de arma/Tarô.
- Sentinela++ acrescenta Regen aos seus bônus de proteção e velocidade. Sua postura reduz pela metade o dano mágico de HP elegível depois de Escudo e mantém a proteção física da Sentinela nativa, com efeito carmesim/dourado e som próprios na execução.
- Cada uso pago de Escuridão custa 12,5% do HP máximo do Auron no início da batalha e reduz seu máximo pelo mesmo valor naquela luta. A redução permanece após KO e reanimação, e volta ao normal na próxima batalha. Escuridão não paga um custo letal de HP nem alimenta Vampirismo.
- Magias ofensivas elegíveis podem ultrapassar 99.999 de dano, até 999.999, com a opção de limite mágico correspondente e Superar limite de dano. Vulnerabilidade não é requisito; o cálculo normal ainda determina o resultado.
- Dark Anima não pode ganhar Regen antes da chegada dos Ecos nem enquanto algum estiver vivo. Quando os dois saem de combate, ela pode usar o Regen com a força existente. Uma Memória sobrevivente pode, em vez disso, ser consumida para protegê-la de um golpe letal e aumentar seu dano naquele encontro.
- Os cinco duelos do Dark Yojimbo começam com emboscada, barras de Overdrive vazias para grupo e aeons e Haste no Yojimbo e nos Ecos. Os Ecos punem acertos repetidos, KO aumenta a pressão e a esfera de salvamento da caverna fica bloqueada durante a sequência. O bloqueio termina na vitória final, ao reiniciar/carregar ou ao sair da caverna.

### Correções

- Dark Anima não rejeita mais dano mágico como Imune. Ela mantém a fraqueza a Sagrado e a absorção de Fogo, Gelo, Trovão, Água e Trevas.
- O encontro original contra Dark Anima solicita a continuação da música de campo do Monte Gagazet em vez da transição para o tema comum de batalha. A continuidade audível e a transição após a vitória ainda precisam de confirmação final no jogo.
- As transformações dos cativos do Dark Bahamut continuam avançando com a entrada de batalha mantida e preservam corretamente seus modelos durante a transformação e seu cancelamento.
- A carta de Tarô correspondente pode ser recuperada em saves que já concluíram o progresso nativo de Ultima Weapon ou Omega Weapon. Encontros forçados não criam recompensas de progresso que não foram conquistadas.
- Toda carta de Tarô com Superar limite de HP também concede Superar limite de MP, incluindo as descrições correspondentes. Isso eleva o teto permitido sem restaurar MP.
- Juramento do guardião ganha efeito de Ápice, e bônus de HP dos equipamentos podem ser aplicados acima do antigo limite de 99.999 quando o personagem tem HP de base suficiente. Atingir um teto maior não concede HP gratuito.
- Absorção de fogo de teste e receitas duplicadas de equipamentos são retiradas da personalização, preservando equipamentos e refinamentos já obtidos.
- Vampirismo causa a perda de HP apropriada em vez de curar um usuário Zumbi. O tratamento da sobrevivência uma vez por batalha e a inicialização dos comandos aprendidos recebem correções.
- Corrigidos o recálculo de equipamentos de HP elevado ao carregar o save, o espaço do HP de seis dígitos na batalha e o controle da fila dos Dark Aeons após KO. As páginas de Passivas no Status mantêm texto legível e separam a Magia Azul do Kimahri de suas passivas.

### Limitações conhecidas

- A expansão de habilidades aprendidas começa desligada e precisa de reinício depois de alterar sua configuração de inicialização. Instale juntos o runtime Hooks e os dados correspondentes de grade, textos, ícones e efeitos do Spira Reforged. A versão de conteúdo é 0.3.0 beta; a distribuição final está pendente.
- Raio Mog ainda pode deixar de aplicar sua penetração de Defesa Mágica em alguns casos de Doublecast; a correção de troca não resolve esse problema separado.
- A aura pode causar uma breve pausa ao carregar pela primeira vez. A aceitação final no jogo das páginas novas, gestos do mouse, HP de seis dígitos e sequências completas dos Dark Aeons permanece pendente.
- Um Overdrive de chefe cancelado num intervalo de admissão fechada ainda pode repetir; parte do controle de alvos continua fora destas correções da fila.
