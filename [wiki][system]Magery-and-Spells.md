# **Sistema:** Ultima Adventures - Sistema de Magia

---

## Índice

1. [Introdução ao Magery](#introdução-ao-magery)
2. [Como Usar Feitiços](#como-usar-feitiços)
3. [Como os Feitiços Funcionam](#como-os-feitiços-funcionam)
4. [Categorias e Tipos de Feitiços](#categorias-e-tipos-de-feitiços)
5. [Requisitos dos Feitiços](#requisitos-dos-feitiços)
6. [Fórmulas de Cálculo de Dano](#fórmulas-de-cálculo-de-dano)
7. [Fórmulas de Cálculo de Benefícios](#fórmulas-de-cálculo-de-benefícios)
8. [Comandos no Jogo](#visão-geral-dos-circles)

---

## Introdução ao Magery

Magery é a principal skill de magia no Ultima Adventures, permitindo aos jogadores conjurar 64 feitiços diferentes através de 8 circles de poder. Cada circle contém 8 feitiços, com circles superiores exigindo mais skill e fornecendo efeitos mais poderosos.

### Conceitos Principais

- **Circles:** Os feitiços são organizados em 8 circles (1º ao 8º)
- **Custo de Mana:** Cada feitiço consome mana baseado no seu circle (4 mana por circle)
- **Reagents:** A maioria dos feitiços requer reagents específicos para conjurar
- **Requisitos de Skill:** Feitiços de circles superiores requerem maior skill de Magery
- **Tempo de Conjuração:** Feitiços de circles superiores levam mais tempo para conjurar

---

## Como Usar Feitiços

### Conjuração Básica

1. **Equipar um Spellbook:** Você precisa de um spellbook equipado para conjurar feitiços
2. **Ter Reagents:** Certifique-se de ter os reagents necessários na sua mochila
3. **Ter Mana:** Verifique se você tem mana suficiente para o feitiço
4. **Conjurar o Feitiço:** Use a interface do spellbook ou digite `[cast <número do feitiço>`

### Métodos de Conjuração

- **Interface do Spellbook:** Clique duas vezes no seu spellbook e selecione um feitiço
- **Linha de Comando:** Digite `[cast 1` para Magic Arrow, `[cast 12` para Fireball, etc.
- **Spell Scrolls:** Use scrolls para conjurar feitiços sem reagents (consome o scroll)

### Movimento Durante Conjuração

- Você pode se mover durante a conjuração, mas o movimento é limitado
- **Limites de Passos:** Baseado na sua skill de Magery:
  - 0-20 Magery: 2 passos
  - 21-40: 4 passos
  - 41-60: 6 passos
  - 61-80: 8 passos
  - 81-100: 10 passos
  - 101-110: 15 passos
  - 111-120: 20 passos
- **Sistema de Avisos:** Você receberá avisos conforme se aproxima do limite de passos
- **Falha do Feitiço:** Mover-se demais causará a falha do feitiço

### Interrupção de Feitiço

- Receber dano durante a conjuração pode interromper seu feitiço
- **Feitiço Protection:** Fornece proteção contra interrupção (veja Informações de Balanceamento)
- Feitiços de circles superiores são mais vulneráveis à interrupção

---

---

## Como os Feitiços Funcionam

### Mecânicas de Feitiço

1. **Seleção de Alvo:** A maioria dos feitiços requer selecionar um alvo
2. **Linha de Visão:** Você deve ter linha de visão até o seu alvo
3. **Alcance:** Feitiços têm alcances máximos (varia por feitiço e era)
4. **Resistência:** Alvos podem resistir efeitos de feitiços usando a skill Magic Resist
5. **Reflexão:** Alguns feitiços podem ser refletidos de volta ao conjurador

### Componentes do Feitiço

- **Custo de Mana:** Custo base é 4 mana × número do circle
- **Reagents:** Materiais necessários (veja descrições individuais dos feitiços)
- **Tempo de Conjuração:** Aumenta com o nível do circle
- **Duração:** Feitiços benéficos têm durações baseadas em skills
- **Cooldown:** 0.75 segundos entre conjurações de feitiços

### Interações de Skills

- **Magery:** Skill primária, determina quais feitiços você pode conjurar
- **EvalInt (Evaluate Intelligence):** Afeta o dano e efetividade dos feitiços
- **Inscription:** Afeta a duração dos feitiços e alguns cálculos de dano/benefício
- **Magic Resist:** Permite que alvos resistam aos efeitos de feitiços

---

## Categorias e Tipos de Feitiços

### 1. Feitiços de Ataque
> **Propósito:** Causar dano aos alvos

**Exemplos:**
- Magic Arrow (1º Circle) - Rápido, baixo dano
- Fireball (3º Circle) - Dano em área
- Energy Bolt (6º Circle) - Alto dano em alvo único
- Flamestrike (7º Circle) - Dano muito alto

**Características:**
- Causam dano baseado em fórmulas (veja Cálculo de Dano)
- Podem ser resistidos
- Podem ter efeitos de área
- Diferentes tipos de dano (Fire, Energy, Cold, etc.)

### 2. Feitiços Benéficos
> **Propósito:** Ajudar você mesmo ou aliados

**Subcategorias:**
- **Cura:** Restaura pontos de vida (Heal, Greater Heal)
- **Buffs de Atributos:** Aumenta atributos (Strength, Agility, Cunning)
- **Defensivos:** Fornecem proteção (Protection, Reactive Armor)
- **Utilidade:** Fornecem habilidades especiais (Night Sight, Teleport)

**Características:**
- Têm durações baseadas em skills
- Não podem se acumular consigo mesmos (anti-stacking)
- Podem ter efetividade baseada em skill

### 3. Feitiços de Maldição
> **Propósito:** Debuff em inimigos

**Exemplos:**
- Weaken (1º Circle) - Reduz Strength
- Clumsy (1º Circle) - Reduz Dexterity
- Feeblemind (1º Circle) - Reduz Intelligence

**Características:**
- Reduzem atributos do alvo
- Podem ser resistidos
- Duração baseada nas skills do conjurador e do alvo

### 4. Feitiços de Utilidade
> **Propósito:** Fornecer funcionalidade fora de combate

**Exemplos:**
- Create Food (1º Circle) - Gera comida
- Teleport (5º Circle) - Viagem instantânea
- Recall (6º Circle) - Viagem para rune
- Gate Travel (7º Circle) - Cria portal

**Características:**
- Sem efeitos de combate
- Frequentemente não têm duração
- Úteis para exploração e conveniência

### 5. Feitiços de Campo (Field)
> **Propósito:** Criar áreas com dano

**Exemplos:**
- Fire Field (4º Circle) - Dano de fogo ao longo do tempo
- Poison Field (5º Circle) - Dano de veneno ao longo do tempo
- Energy Field (6º Circle) - Dano de energia ao longo do tempo

**Características:**
- Criam áreas de dano persistentes
- Dano ao longo do tempo
- Podem ser atravessadas (com dano)

### 6. Feitiços de Invocação
> **Propósito:** Invocar criaturas para lutar

**Exemplos:**
- Summon Creature (4º Circle) - Invocação básica
- Energy Vortex (8º Circle) - Invocação poderosa
- Summon Daemon (8º Circle) - Invocação muito poderosa

**Características:**
- Criaturas invocadas lutam por você
- Duração baseada em skills
- Classe Sorcerer recebe bônus de duração

---

## Requisitos dos Feitiços

A maioria dos feitiços requer reagents. Reagents comuns incluem:
- **Bloodmoss** - Usado em muitos feitiços
- **Black Pearl** - Componente comum
- **Garlic** - Usado em cura e utilidade
- **Ginseng** - Usado em cura e buffs
- **Mandrake Root** - Usado em circles superiores
- **Nightshade** - Usado em maldições
- **Spider's Silk** - Usado em feitiços defensivos
- **Sulfurous Ash** - Usado em feitiços de fogo

### Requisitos de Skill

| Circle | Magery Mínimo | Custo de Mana | Faixa Típica de Skill |
|--------|---------------|---------------|-----------------------|
| 1º | 0.0 | 4 | 0-20 |
| 2º | 8.1 | 7 | 8-30 |
| 3º | 16.2 | 11 | 16-40 |
| 4º | 24.3 | 16 | 24-50 |
| 5º | 32.4 | 22 | 32-60 |
| 6º | 40.5 | 28 | 40-70 |
| 7º | 48.6 | 36 | 48-80 |
| 8º | 56.7 | 48 | 56-100 |

**Nota:** Os custos de mana seguem uma progressão polinomial balanceada `(~0.5×circle² + 1.5×circle + 2)`, projetada para crescimento controlado nos circles superiores.

### Outros Requisitos

- **Linha de Visão:** Necessária para feitiços com alvo
- **Espaço na Mochila:** Necessário para feitiços que criam itens
- **Alvo Válido:** Alguns feitiços têm requisitos específicos de alvo

---

## Fórmulas de Cálculo de Dano
### Sistema NMS (New Magic System)

**Fórmula:**
```
Base Damage = Dice(dice, sides, bonus)
EvalInt Benefit = NMSUtils.getDamageEvalBenefit(Caster)
Final Damage = Floor(Base Damage × EvalInt Benefit)
```

**Exemplo:**
```
Magic Arrow:
- Base: Dice(1, 3) + 2 = 3-5 dano
- Com EvalInt 100: ~1.0x multiplicador
- Final: 3-5 dano (limitado a 8)
```

### Tipos de Dano

Os feitiços causam diferentes tipos de dano:
- **Physical:** Dano físico direto
- **Fire:** Dano baseado em fogo
- **Cold:** Dano de gelo/congelamento
- **Poison:** Dano tóxico (frequentemente DoT)
- **Energy:** Dano de energia mágica

## Fórmulas de Cálculo de Benefícios

### Feitiços de Cura

**Fórmula:**
```
Heal Amount = NMSUtils.getBeneficialMageryInscribePercentage(Caster) / 3
Bonus = 20% ao curar outros (não a si mesmo)
Final Heal = Heal Amount × (1.0 ou 1.2)
```

**Exemplo:**
```
Heal com Magery 100, Inscription 100:
- Base: ~33 HP
- Curando outros: ~40 HP (bônus de 20%)
```

### Feitiços de Buff de Atributos (Strength, Agility, Cunning)

**Fórmula Base:**
```
Percent = 1 + (Inscription.Fixed / 100)
Percent = Percent × 0.01
Percent = Percent × (0.8 se Inscription >= 120 senão 0.6)
Base Bonus = Target Stat × Percent
```

Existe um balanceamento para feitiços conjurados em sequencia.

```
Reduction Factor = Random(0.50, 0.70)  // 50-70% do valor original
Final Bonus = Base Bonus × Reduction Factor
Minimum = 1 ponto (se original > 0)
```

**Fórmula de Duração:**
```
Base = Random(10, 30)
Bonus = Ceiling(Inscription × 0.25) + TierBonus
PreCap = (Base + Bonus) × 0.70  // Redução de 30%
Final = Clamp(PreCap, 15, 60)   // Mín 15s, Máx 60s
```

**Anti-Stacking:**
- Não pode reconjurar enquanto o buff está ativo

---

## Comandos no Jogo
- `[cast <número>` - Conjurar feitiço por número
- `[skills` - Ver suas skills
- `[stats` - Ver suas estatísticas