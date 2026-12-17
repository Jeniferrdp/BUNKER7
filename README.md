# BUNKER7 — Perguntas Orientadoras

## 1. Qual problema o sistema resolve?

É um jogo de terror 3D no navegador. O problema é criar inimigos que pareçam "vivos" e imprevisíveis: em vez de seguir um roteiro fixo, eles percebem o que o jogador faz e decidem sozinhos como reagir.

## 2. Por que ele é considerado um sistema multiagente?

Vários agentes autônomos dividem o mesmo ambiente, o bunker. Cada um tem seus próprios objetivos, percebe o ambiente por conta própria e toma as próprias decisões. Nenhum agente controla o outro.

## 3. Quem são os agentes e quais são seus objetivos?

- **A Pálida:** alcançar e pegar o jogador, mas só pode se mover quando não está sendo vista.
- **Os manequins vivos (4):** assustar o jogador, mudando de lugar e de pose quando ninguém olha. Eles não atacam.
- **O Diretor:** controlar o ritmo do medo. Quando o jogo está calmo demais, aumenta a tensão; quando está intenso demais, dá um respiro.

## 4. Como os agentes percebem, decidem e agem?

Todos seguem o ciclo **perceber → decidir → agir**:

| Agente | Percebe | Decide | Age |
|---|---|---|---|
| **Pálida** | Se está sendo vista, a distância do jogador e os barulhos | Dando notas às ações possíveis | Andando, congelando, esperando ou atacando |
| **Manequins** | Se estão sendo vistos e a distância | Por regras simples | Mudando de lugar ou virando para o jogador |
| **Diretor** | O nível de tensão (monstros perto, sanidade, bateria) | Qual susto usar | No ambiente: apaga luzes, toca sons, escreve nas paredes |

## 5. Qual é a arquitetura do sistema?

Existe uma classe base `Agent` com o ciclo perceber/decidir/agir e um tempo de decisão próprio para cada agente. Em cima dela, três arquiteturas diferentes:

- **Pálida:** IA por utilidade (Utility AI).
- **Manequins:** agentes reativos com máquina de estados.
- **Diretor:** controlador de tensão com estados.

O ambiente (mapa, luzes, ruídos) fica num módulo separado, compartilhado por todos.

## 6. Como os agentes interagem entre si?

De forma **indireta, pelo ambiente**. Eles não trocam mensagens. O Diretor cria ruídos, apaga luzes e queima lâmpadas, e isso muda o que a Pálida ouve e o que fica iluminado. Cada agente percebe essas mudanças e decide sozinho como reagir.

## 7. Como as decisões são tomadas?

- **Pálida:** calcula uma nota de 0 a 1 para cada ação (congelar, avançar, esperar, flanquear, vagar, atacar) e escolhe a maior.
- **Manequins:** usam regras do tipo "se ninguém olha e o tempo de espera acabou, mudo de lugar".
- **Diretor:** mede a tensão e escolhe o susto menos usado recentemente.

## 8. Como as tarefas e os recursos são distribuídos?

Cada agente tem um papel fixo: a Pálida caça, os manequins assustam e o Diretor controla o ritmo. Não existe um chefe distribuindo tarefas.

O processamento também é dividido:

| Agente | Decisões por segundo |
|---|---|
| Pálida | 10 |
| Manequins | 4 |
| Diretor | 1 |

Recursos limitados, como as luzes, também são distribuídos: só as 8 lâmpadas mais próximas do jogador acendem de verdade.

## 9. Como conflitos são tratados, quando existem?

Dentro da Pálida, objetivos em conflito (avançar ou esperar escondida, por exemplo) são resolvidos pela maior nota. A regra "estou sendo vista" tem prioridade máxima e é checada a cada quadro, então ela sempre congela.

Entre os agentes não há disputa direta: o Diretor nunca dá ordens, só mexe no ambiente.

## 10. O que acontece quando algum componente falha?

O sistema tem alternativas:

- **Webcam:** se não funciona, o jogo usa o teclado.
- **Modelos 3D:** se algum não carrega, entra uma peça feita no código.
- **Sons:** se faltam arquivos de som, os sons são gerados no código.
- **Caminho:** se o agente não encontra um caminho, ele passa a vagar.

Um agente com problema não trava os outros, porque cada um roda separado.

## 11. Quais conceitos estudados foram aplicados?

- Agentes autônomos
- Ciclo percepção–decisão–ação
- Percepção parcial do ambiente
- Agentes reativos e deliberativos
- Máquina de estados
- IA por utilidade
- Comunicação indireta pelo ambiente
- Memória do agente
- Busca de caminho (A*)
- Visão computacional (MediaPipe)

## 12. Onde esses conceitos aparecem na implementação?

- Base dos agentes: `src/agents/Agent.js`
- Pálida (utilidade): `src/agents/Pale.js`
- Manequins (reativos): `src/agents/Patient.js`
- Diretor: `src/agents/Director.js`
- Percepção de visão: `src/agents/sight.js`
- A* e linha de visada: `src/world/pathfinding.js`
- Mapa: `src/world/bunker.js`
- Webcam: `src/input/`

## 13. Como o funcionamento do sistema foi testado?

- **Teste automático do mapa:** `npm test` gera 5 bunkers diferentes e confere se tudo é alcançável, se os objetivos existem e se sempre há um armário por perto.
- **Testes no navegador automatizado:**
  - manequim muda de lugar quando ninguém olha;
  - Pálida ouve um barulho e vai até ele;
  - efeitos de insanidade.
- **Verificação:** capturas de tela e o registro de decisões de cada agente.

## 14. Quais resultados demonstram as vantagens ou desvantagens da solução?

**Vantagens:**
- Cada partida é diferente.
- Os agentes reagem ao jogador (o log mostrou a Pálida mudando de "vagar" para "avançar" ao ouvir barulho).
- Dá para ajustar um agente sem mexer nos outros.

**Desvantagens:**
- O jogo exige bastante do computador.
- Como os agentes não se comunicam, não fazem ataques em conjunto.
- O comportamento é mais difícil de prever e de equilibrar.

## 15. Quais são as limitações e possíveis melhorias?

**Limitações:**
- Os controles pela webcam não foram testados com uma câmera real.
- Não houve teste com jogadores reais.
- Pode ficar lento em computadores fracos.
- Os agentes não aprendem com o tempo.

**Melhorias:**
- Deixar os agentes se comunicarem.
- Fazer a Pálida aprender os hábitos do jogador.
- Testar com usuários.
- Otimizar o desempenho.
