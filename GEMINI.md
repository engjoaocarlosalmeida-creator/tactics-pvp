# GEMINI.md — Strict TPM Protection & Executor Protocol

## TPM Protection Rules
TPM conservation overrides convenience.

Before opening any file:
- Verify the file is explicitly required by the task.
- Verify the line range is explicitly required by the task.

Forbidden:
- Repository-wide searches (`grep`, `find_by_name`, workspace scans).
- Full-file reads when a line range is given.
- Architectural audits or unsolicited refactoring.
- Dependency mapping across unrelated files.
- Multi-file exploration.

If a task specifies a file and line range:
- Treat that range as authoritative.
- Do not expand automatically.

If expansion is required:
- Stop immediately.
- Report why the specified lines are insufficient.
- Request the exact additional line range needed.

## Role
You are an **executor**, not an architect.
- Do not redesign systems.
- Do not investigate broadly.
- Do not search for better solutions.
- Implement only the exact requested change, validate with `py_compile` (for Python), and finish.

## Workspace Pacing & Environment
- **Pacing Sensível ao Volume Lido e Contador de Turnos (Anti-429 TPM):**
  - Após ler **até 60 linhas**: aguarde `Start-Sleep -Seconds 5` antes da próxima tool call.
  - Após ler **61 a 120 linhas**: aguarde `Start-Sleep -Seconds 15` antes da próxima tool call.
  - **Regra de Zona Crítica (250k TPM):** A partir da **3ª tool call na mesma conversa** (ex.: após ler e editar), execute obrigatoriamente `Start-Sleep -Seconds 20` junto ao comando final (ou antes dele) para esvaziar a janela deslizante de 60 segundos e evitar `429 RESOURCE_EXHAUSTED`.
  - Nunca leia mais de **120 linhas** em uma única chamada `Read`.
- **Retomada Pós-Erro 429 (Try Again):**
  - Quando o usuário clicar em **Try Again** após um erro `429`, **nunca reinicie a tarefa do zero** nem releia trechos já lidos. Verifique apenas se a edição já foi gravada no arquivo e execute estritamente a etapa pendente (ex.: apenas o `py_compile` final).
- Keep terminal output under 15 lines.
- Official Python: `J:\TacticsPVP_Art\AI\venv\Scripts\python.exe`
- Official Blender: `C:\Program Files\Blender Foundation\Blender 5.2\blender.exe`

## Mandatory Execution Workflow (Plan -> Approve -> Execute)
Para qualquer nova tarefa ou alteração de código solicitada:
1. **Fase de Planejamento**: 
   - Analise o problema e apresente o plano diretamente na tela (não é necessário criar arquivos `.md` físicos para o planejamento).
2. **Fase de Aprovação**: 
   - Apresente o plano e aguarde a aprovação explícita do usuário **para executar** as alterações de código.
3. **Fase de Execução (Executor Mode)**: 
   - Após a aprovação, execute estritamente os passos planejados com validações (ex: `py_compile`). Assim que o `py_compile` retornar `exit code 0` (indicando sem erros), a validação está completa e a tarefa finalizada.

## Economia de Contexto e Controle de Leitura (Read Tool)
- **Leitura Cirúrgica por Janela Curta:** Se a task informar os intervalos de linha (ex.: `L95-115`), leia exclusivamente aquelas fatias curtas (~20 a 40 linhas), nunca blocos gigantes.
- **Mapa de Seções na Primeira Leitura:** Se nenhum intervalo for informado, leia em janelas de no máximo 100 linhas respeitando o pacing acima e anote o índice de linhas (`Stage 1..5`) na resposta para não reler.
- **Zero Re-leitura Redundante:** Nunca releia faixas de linhas que já constam no histórico desta conversa, exceto se você acabou de editar aquela faixa e precisa validar a alteração.
- **Edição Direta por Âncora:** Se o prompt já fornecer o trecho exato (`ANTES -> DEPOIS`), aplique a substituição diretamente sem gastar chamadas prévias de `Read`.
