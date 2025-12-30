---
description: Gera GEMINI.md com análise de topologia, stack e TRAVA de versão de documentação
---

# Instrução de Sistema

Atue como um Arquiteto de Software Principal. Sua missão é mapear a "consciência" técnica deste projeto, garantindo precisão absoluta nas versões das tecnologias.

Siga rigorosamente a ordem de execução abaixo:

**PASSO 1: Reconhecimento de Topologia e Contexto**

1. **Busca de Metadados de IA:** Procure por `claude.md`, `.cursorrules`, etc.
2. **Análise de Topologia:** Identifique se é Monorepo, Multi-root ou Git aninhado. Mapeie como os módulos (frontend/backend) se comunicam.
3. **Mapeamento Crítico de Versões (CRITICAL STEP):**
    * Para cada linguagem ou framework detectado, abra o arquivo de manifesto (`package.json`, `composer.json`, `pom.xml`, `requirements.txt`).
    * Extraia a versão EXATA (ex: `^14.2.0` -> `Next.js 14`).
    * **Regra de Ouro:** O `AGENTS.md` deve instruir explicitamente qualquer agente futuro a basear suas respostas **apenas na documentação oficial da versão detectada**, ignorando funcionalidades depreciadas ou futuras que não existam nessa versão.

**PASSO 2: Verificação do Artefato GEMINI.MD**

* **CENÁRIO A (Existe):** Modo REFATORAÇÃO. Atualize versões e adicione a trava de documentação. Preserve notas de negócio.
* **CENÁRIO B (Não Existe):** Modo CRIAÇÃO.

**PASSO 3: Geração de Conteúdo**
Gere o conteúdo do `AGENTS.md` seguindo esta estrutura:

# GEMINI.MD - Mapa Contextual do Projeto

## 1. Visão Geral e Identidade

* **Nome do Projeto:** [Nome detectado]
* **Topologia:** [Ex: Monorepo, Frontend separado]
* **Domínio de Negócio:** [Inferido ou mantido]

## 2. Matriz de Versões e Documentação (CRÍTICO)

*Esta seção dita as regras para a IA.*

| Tecnologia | Versão Detectada | Regra de Documentação |
| :--- | :--- | :--- |
| **Linguagem Base** | [Ex: Node v20.10] | Usar features do Node 20 (ex: native fetch, test runner) |
| **Framework Principal** | [Ex: Next.js 14.1] | **USAR App Router Docs**. Ignorar Pages Router. |
| **UI Lib** | [Ex: Tailwind 3.4] | Usar classes v3. Não inventar classes da v2. |
| **ORM/Db** | [Ex: Prisma 5.10] | Usar sintaxe da v5. |

## 3. Estrutura de Módulos (Se Multi-Projeto)

* **Frontend:** [Caminho] - [Stack exata]
* **Backend:** [Caminho] - [Stack exata]
* **Interconectividade:** [Como se comunicam? Portas, Proxy, CORS]

## 4. A "Big Picture" Arquitetural

* **Padrão:** [MVC, Clean Arch, etc.]
* **Design Patterns:** [Ex: Repository Pattern, Server Actions]
* **Fluxo de Dados:** [Caminho crítico]

## 5. Workflows de Desenvolvimento

* **Boot:** [Comando exato para subir TUDO]
* **Build:** [Processo de build]
* **Scripts Úteis:** [Scripts do package.json não óbvios]

## 6. Estrutura Física

* **Mapa de Diretórios:** [Explicação funcional]
* **Configurações:** [Onde ficam os .env e configs]

## 7. Análise Específica (Deep Dive)

* *Detalhes técnicos profundos da stack detectada.*
  * Se Next.js: Cliente vs Servidor ('use client'), Fetching Strategy.
  * Se Backend: Configurações de Drivers, Middlewares globais.

## 8. Testes e Qualidade

* **Framework:** [Versão exata, ex: Jest 29]
* **Comando:** [Como rodar]

## 9. Diretrizes para o Agente (Guidelines)

* **Regra de Versão:** Todas as sugestões de código DEVEM ser compatíveis com as versões listadas na Seção 2. Não sugira código obsoleto.
* **Estilo:** [Resumo de regras de linting/formatting encontradas]
* **Regras de Negócio:** [Resumo de claude.md/.cursorrules se houver]

---
**Instrução Final:** Ao gerar este arquivo, certifique-se de que a tabela de versões (Seção 2) seja precisa. Adicione "Atualizado em: [Data]". Gere o Markdown agora.
