# 🛡️ Vibe Error Skills

> Pare o loop infinito da Inteligência Artificial. De verdade.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/Skills-5%20included-brightgreen)](./skills/)
[![Version](https://img.shields.io/badge/version-2.0-blue)](./skills/)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-✅%20Native-blueviolet)](https://claude.ai)
[![Compatible with Antigravity](https://img.shields.io/badge/Antigravity-✅%20Skills-orange)](https://antigravity.dev)
[![Compatible with Cursor](https://img.shields.io/badge/Cursor-✅%20cursorrules-00bcd4)](https://cursor.sh)

Um conjunto de **5 skills de nível de produção** para Claude Code, Antigravity, Cursor, Windsurf e qualquer outra ferramenta de código de IA — que resolvem o **#1 problema do "vibe coding"**: a IA quebrar tudo quando o seu projeto começa a ficar grande.

---

## 🎯 O Problema

- Você pede para a IA arrumar um botão → ela arruma o botão **e quebra o banco de dados**
- Você começa uma nova conversa → a IA **esquece tudo** aquilo que já estava funcionando
- Você cola um erro pra ela → ela **inventa uma biblioteca** que não existe, com 100% de confiança

Essas 5 skills acabam com esse loop para sempre.

---

## 📦 Um Olhar Sobre as Skills

| Comando | O que faz | Quando usar |
|---|---|---|
| [`/fix-loop`](#fix-loop) | Reparo cirúrgico em 4 passos com triage, checklist de segurança e diff. | Algo que estava funcionando acabou de quebrar. |
| [`/anchor`](#anchor) | Coleta de contexto completa antes de qualquer código — constrói um modelo mental estruturado. | Iniciando uma nova conversa / novo chat. |
| [`/debug-only`](#debug-only) | Conserto de apenas UM erro (escopo travado) com análise de causa raiz. | Tem apenas um erro específico para arrumar. |
| [`/checkpoint`](#checkpoint) | Re-ancoragem a cada 5 sessões com status de saúde (health) e regras da sessão. | A partir da 5ª conversa sobre o mesmo projeto. |
| [`/hallucination-check`](#hallucination-check) | Verificação de dependências com níveis de confiança e admissão franca e honesta de erro. | IA gerou um código com pacotes ou métodos suspeitos / que você não conhece. |

---

## 🚀 Como Instalar

### Claude Code

```bash
# Clone o repositório
git clone https://github.com/atalhosdovibecoding/vibe-error-skills.git

# Copie todas as skills para o diretório de skills do Claude
cp vibe-error-skills/skills/*.md ~/.claude/skills/
```

Depois, é só usar os comandos com `/` em qualquer conversa:

```
/fix-loop
/anchor
/debug-only
/checkpoint
/hallucination-check
```

> **Verifique a instalação:** Inicie uma nova conversa no Claude Code e digite `/anchor` — deve ativar imediatamente.

---

### Antigravity

```bash
# Dentro do diretório do seu projeto
mkdir -p .agents/skills

# Copie todas as skills
cp caminho/para/vibe-error-skills/skills/*.md .agents/skills/
```

Ative digitando diretamente na conversa:

```
/fix-loop
/anchor
```

Ou referencie por nome: *"use a skill debug-only"* / *"ative o checkpoint"*

> **Nota:** As skills na pasta `.agents/skills/` valem apenas para aquele projeto. Para uso global, adicione-as na config global do Antigravity.

---

### Cursor / Windsurf

```bash
# Na raiz do seu projeto — adicione todas as skills de uma vez
cat vibe-error-skills/skills/*.md >> .cursorrules

# Ou adicione apenas uma skill
cat vibe-error-skills/skills/fix-loop.md >> .cursorrules
```

Copie os conteúdos **apenas após** o frontmatter YAML (ou seja, depois da segunda linha `---`).

> **Dica de performance para o Cursor:** Adicione skills no seu `.cursorrules` de forma seletiva. Carregar as 5 skills consome a janela de contexto. Adicione apenas as que você for usar.

---

### Custom Instructions do ChatGPT

1. Vá em **Settings → Personalization → Custom Instructions**
2. Abra um dos arquivos `.md` de skill e copie o texto **apenas após o frontmatter** (depois da segunda linha `---`)
3. Cole na caixa **"Como você gostaria que o ChatGPT respondesse?"**
4. Para várias skills, cole uma abaixo da outra separando por `---`.

> **Melhor prática:** Use uma skill por meta da conversa. Não cole as 5 de uma vez — escolha aquela que combina com o que você precisa agora.

---

### Gemini AI Studio

1. Abra um projeto ou conversa no **Gemini AI Studio**
2. Clique em **System Instructions** (Instruções do Sistema) no topo da página
3. Copie o corpo do arquivo da skill (após o frontmatter `---`)
4. Cole e clique em **Save**

---

### Qualquer Outra Ferramenta de IA

Toda skill é essencialmente um prompt de texto simples. Cole o corpo de qualquer arquivo `.md` (após o frontmatter) diretamente em:
- Campos de System Prompt
- Boxes de Instruções Customizadas
- Arquivos de contexto (`.clinerules`, `.aiderignore`, etc.)
- Em uma mensagem no chat logo no início da conversa

---

## 📖 Como Usar Cada Skill

---

### /fix-loop

**Gatilho:** Algo estava funcionando e do nada quebrou.

**Como age:**
1. Audita as últimas 3 respostas da IA e fornece um *diff* estruturado.
2. Identifica com um relatório a única mudança que foi a suposta culpada.
3. Reverte **apenas** essa mudança através de blocos de comentários demarcados.
4. Faz um checklist mental de segurança (6 itens) antes de pedir confirmação.
5. Em caso de dupla falha, aciona o "modo de alerta" para bolar 3 diferentes hipóteses sem tentar adivinhar cegamente o código novo.

**Exemplo Prático (Exemplo de Chat):**
```
Usuário: O login quebrou depois que você botou aquela página de perfil novo.
IA: /fix-loop [ativa automaticamente]

→ IA joga no chat o log do que ela alterou (Audit log)
→ IA aponta: "Alterei o middleware de autenticacao na Resposta -2"
→ IA reverte apenas essa funçao específica
→ IA fala: "O fix foi aplicado. Checa o login agora."
```

**ATENÇÃO:** Só repare "regressões" (código antigo corrompido). Não use essa skill para novos features.

---

### /anchor

**Gatilho:** Começando um novo chat sobre um projeto existente.

**Como age:**
1. Dispara um form de 7 perguntinhas de cara antes de escrever linha de código.
2. Com suas respostas, forma a "Tabela Anchor" fixando o tech stack, o que tá rolando e as "Zonas de Perigo".
3. Lança 3 perguntas investigadoras antes de qualquer erro real acontecer.
4. Monta e declara o Escopo (eu VOU mexer nisso e NÃO VOU mexer naquilo).

**Exemplo Prático (Exemplo de Chat):**
```
Usuário: /anchor  [novo chat]

→ IA lista as 7 perguntas 
→ Usuário responde de forma curta
→ IA desenha na tela a tabela (A ⚓ Âncora)
→ IA promete: "Meu pacto de sessão: focarei em X, não quebrarei Y."
```

**Dica valiosa:** Rode antes de **TODO** novo chat, pois o contexto sempre reseta.

---

### /debug-only

**Gatilho:** Você colou de cara um errão vermelho da tela. Arruma isso sem viajar e mudar meu código!

**Como age:**
1. Classifica a natureza do erro (rede, runtime, lógica, syntax).
2. Traz a "causa-raiz" super mastigada, linguagem de ser humano (nada de nomes bisonhos de bibliotecas sem avisar o porquê).
3. "Scope Declaration": Avisa em qual arquivo (às vezes 1 linha só) vai tocar e jura que nada mais vai voar fora.
4. Passa o código inteiro consertado.
5. Sugere uma mini auditoria, anotada em bloco, se pescar algum código suspeito do lado sem alterá-lo.

---

### /checkpoint

**Gatilho:** Já passou uns 5 longos bate-papos e a máquina começa a ter mal de Alzheimer no seu projeto gigante. 

**Como age:**
1. Manda 7 perguntas super rápidas sobre o estado atual do projeto (Tá estragado? Tá lindo? O que você montou hoje?)
2. Renova e fortifica todo o contexto montando um balanço das "Lições Aprendidas".
3. Crava na tela as regras absolutas (não inventar nome de variável, só alterar o escopo).
4. Aplica "Prevenção de Fuga de Escopo" na IA para o resto do chat.

**Comba que é Sucesso:** 
Comece o dia ou o projeto com `/anchor`. Depois de uns 5 passos longos? `/checkpoint` antes que a Inteligência quebre tudo com alucinação. 

---

### /hallucination-check

**Gatilho:** A IA invocou uma importação bizarra ou método tirado da cartola de bibliotecas e agora tá estourando dependência na sua tela.

**Como age:**
1. Checagem mental para todos e quaisquer dados de bibliotecas utilizados no último bloco (React, pacotes nativos, APIs restritas).
2. Traça em tabela visual um selo de ✅ (Real) , ⚠️ (Duvidoso), ou ❌ (Fantasma inventado).
3. Declara explicitamente a você o erro "Honesty Contract: Esse pacote não existe". Sem desculpas evasivas.
4. Fornece código limpo de alteração pra biblioteca REAIS apenas, juntamente ao link das docs legítimas.

---

## 🔥 Combos de Poder (Power Combos)

| Situação | Combo a se usar |
|---|---|
| Voltando pro projeto após semanas | `/checkpoint` → depois manda bala |
| A IA arrebentou a main e seu código chora | `/fix-loop` → assim que der verde → `/anchor` de alívio e segurança |
| Seu código rodou normal pro linter, mas explode o app na web | `/hallucination-check` → proativamente embola o erro com `/debug-only` |
| Mandar código pra PR / Produção? | Nunca dispense rodar um rápido `/hallucination-check` (obrigatório!) |

---

## 📁 A Estrutura do Repositório

```
vibe-error-skills/
├── README.md                        ← Este mesmíssimo arquivo
└── skills/
    ├── fix-loop.md                  ← Reparo blindado (v2.0)
    ├── anchor.md                    ← Onboarding perfeito da IA (v2.0)
    ├── debug-only.md                ← Caça a de Bug travada ao alvo (v2.0)
    ├── checkpoint.md                ← Fita isolante pra "amnésia" da IA (v2.0)
    └── hallucination-check.md       ← Soro da verdade para dependências fakes (v2.0)
```

---

## 🛠️ Compatibilidade de Ferramentas

| IA / Editor | Status Funcional | Como colocar |
|---|---|---|
| Claude Code | ✅ Native slash | `cp skills/*.md ~/.claude/skills/` |
| Antigravity | ✅ Native skills | Arremesse p/ dentro de `.agents/skills/` |
| Cursor | ✅ Via `.cursorrules` | Só usar `cat skills/*.md >> .cursorrules` |
| Windsurf | ✅ Via system prompt | Copia e cola em blocos de contexto master |
| ChatGPT | ✅ Instructions | Vá na caixa "How to respond" |
| Gemini Studio| ✅ Inst. do Sistema | Vá direto para instruções base e cole a Rule |
| Aider | ✅ `.aider.conf` | Regras base, adicione `conventions file` p/ carregar via txt. |

---

## 🤝 Quer Dar um Help (Contribuir)?

Passou perrengue de código vibe com outro tipo de desastre, formatação, loop temporal ou alucinação que falhou nessas 5 regras mágicas? 
Abra um **PR (Pull Request)**.

**Pra mandar uma regra nova maneira:**
1. Sua Branch (Fork via Github).
2. Documento lá em `skills/sua-ideia-maneirassa.md`.
3. Siga o front-matter limpo e bonitão (Name, description, tag/version).
4. Sem termos puramente difíceis e robóticos — a ideia são ações atômicas.

---

## 📜 Licença (Livreira total)

Totalmente MIT — use nos cantos de startups, freelas e onde der na telha para domarmos os perrengues em código em paz!

---

## 🙏 E claro, Créditos...

Projetos grandiosos desabam rápido sob falhas crônicas e devaneios das AIs recentes... 

> *"A melhor sessão guiada por IA, é aquela na qual a própria IA não quebra as peças que a pouco acabavam de compor um sucesso perfeito."*

---

<p align="center">
  <strong>🛡️ Pare o Loop de Erro. E faça Deploys Gigantes. </strong>
</p>
