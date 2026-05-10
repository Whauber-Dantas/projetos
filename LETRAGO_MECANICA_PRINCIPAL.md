# LETRAGO — Mecânica Principal (Magia das Letras)

## Visão central
No universo de **LETRAGO**, palavras possuem poder mágico e a aprendizagem acontece como consequência natural da aventura.

- **Letras** = habilidades básicas
- **Sílabas** = combos rápidos
- **Palavras** = magias avançadas
- **Frases** = feitiços supremos

Princípio de design: **“aprender sem parecer aula”**.

---

## Loop principal de gameplay
1. **Explorar**
   - Mapa 2D pixel art com aldeias, cavernas, florestas, rios mágicos e torres.
   - Atividades: encontrar letras, conversar com NPCs, resolver puzzles e enfrentar criaturas do silêncio.

2. **Aprender letra nova**
   - Cada letra desbloqueia: som, animação mágica, escrita guiada e feitiço associado.
   - Exemplo: ao aprender **A**, o jogador desbloqueia a magia **ABRIR** para portas seladas.

3. **Aplicar em desafio imediato**
   - A nova letra é usada em puzzles, combate ou exploração para consolidar aprendizado.

4. **Combinar e evoluir**
   - Progresso de letra → sílaba → palavra → frase.
   - O jogador sente ganho de poder e domínio linguístico ao mesmo tempo.

5. **Recompensa narrativa e sistêmica**
   - Cenários restaurados, novas áreas abertas, vínculos com personagens e progressão de atributos.

---

## Mecânica de traçado (varinha)
Referências funcionais: *Okami*, *Scribblenauts*, *Zelda DS*.

### Reconhecimento de entrada
O sistema valida:
- direção do traço
- formato geral
- sequência de segmentos

### Feedback ao jogador
- **Verde**: correto
- **Azul**: quase certo
- **Vermelho**: incompleto/incorreto

### Regra de poder
Quanto melhor o traço, maior potência/precisão do feitiço.

---

## Sistema de energia das palavras

### 1) Letra (nível básico)
- `B` → barreira
- `L` → luz
- `P` → paralisar

### 2) Sílaba (nível intermediário)
- `BA` → escudo forte
- `FO` → mini fogo
- `LU` → clarão

Uso: combos curtos, resposta rápida, utilidade tática.

### 3) Palavra completa (nível avançado)
| Palavra | Efeito |
|---|---|
| FOGO | ataque explosivo |
| ÁGUA | cura |
| PORTA | teleporte |
| AMIGO | invoca Orbi |
| VIDA | revive aliados |

### 4) Frase (nível supremo)
Frases completas alteram o estado do mundo (purificação de áreas, desbloqueios globais, eventos épicos).

---

## Combate linguístico (não tradicional)
Inimigos são “erros vivos” da linguagem:
- letras faltando
- sílabas quebradas
- palavras embaralhadas

Vitória ocorre ao:
- completar palavras
- corrigir frases
- reorganizar sílabas

Resultado: alfabetização vira mecânica de combate, não minijogo separado.

---

## Bosses temáticos por competência

### GNORBAL — Letras faltando
- Mecânica: completar palavras incompletas.
- Exemplo: `G_LEM` → `GOLEM` (jogador desenha “O”).

### ARANHAVOZ — Sílabas
- Mecânica: ordenar sílabas corretamente.
- Exemplo: `CA + SA` → `CASA`.

### GARRALFA — Anagramas
- Mecânica: reorganizar letras sob pressão de tempo.
- Exemplo: `RGOA` → `OGRO`.

### ONDIVOX — Frases
- Mecânica: montar frases completas com sentido.
- Exemplo: “O rio canta músicas.”
- Cada acerto limpa parte do rio corrompido.

---

## Progressão do personagem (Liro)
| Atributo | Evolução |
|---|---|
| Leitura | acertos de letras |
| Magia | formação de palavras |
| Coragem | vitórias em bosses |
| Conhecimento | livros encontrados |
| Criatividade | palavras extras descobertas |

---

## Palavras secretas (exploração opcional)
Palavras fora da missão principal (ex.: `SOL`, `LUA`, `ESTRELA`) podem liberar:
- áreas secretas
- cosméticos
- magias raras

Efeito pedagógico: curiosidade e leitura espontânea.

---

## Ajuda inteligente (erro sem punição agressiva)
Se o jogador falhar:
- Orbi oferece dica contextual
- Bela sugere próximos passos
- linhas-guia aparecem
- letras parciais brilham como pista

Mensagem do sistema: **“errar faz parte da magia”**.

---

## Clímax: Pangrama Sagrado
No final, o jogador cria uma frase usando todo o alfabeto.
Isso ativa o feitiço supremo contra o Caos Silenciador, com reação global do mundo (letras no céu, mapa restaurado, retorno visual de tudo que foi aprendido).

---

## Modo cooperativo local (opcional)
- **Jogador 1 — Liro**: desenha letras e lança magias.
- **Jogador 2 — Bela**: organiza sílabas, interpreta pistas e resolve puzzles.

Ganhos: colaboração, engajamento social e aprendizagem em dupla.

---

## Pilares de design para toda feature
Toda mecânica nova deve reforçar a ideia central:

> **As palavras curam o mundo.**

Checklist de validação:
- abre caminho por linguagem?
- transforma erro em aprendizagem?
- integra narrativa + gameplay + alfabetização?
- recompensa descoberta espontânea?
