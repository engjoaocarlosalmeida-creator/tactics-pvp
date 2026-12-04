# Workspace Agent Rules (250K TPM Free Tier Safe)
- **Chunked Reads Only:** Read strictly 1 file per turn, max 150 lines via `view_range`.
- **15s Pacing:** Run `Start-Sleep -Seconds 10` before any second read or edit to stay under 250K TPM.
- **Terse Terminal Output:** Keep terminal stdout under 15 lines; never dump full logs or huge tracebacks.
- **Session Cap:** Complete task within 4 turns max; never combine full audit + edit + test script in one session.
- **Project Paths:** Python=`J:\TacticsPVP_Art\AI\venv\Scripts\python.exe` (always run `-m py_compile` after edits); Blender=`C:\Program Files\Blender Foundation\Blender 5.2\blender.exe`. Never touch third-party custom nodes.
## Economia de Contexto e Controle de Leitura (Read Tool)
- **Mapa de Seções na Primeira Leitura:** Ao abrir um arquivo pela primeira vez na conversa, leia o bloco completo necessário de uma só vez (evite fatiar em dezenas de chamadas pequenas) e registre no seu raciocínio/plano os intervalos exatos de linha de cada seção (`Stage 1..5`).
- **Zero Re-leitura Redundante:** Nunca releia faixas de linhas que já constam no histórico desta conversa, exceto se você acabou de editar aquela faixa e precisa validar a alteração.
- **Edição Direta por Âncora:** Se o prompt já fornecer o trecho exato (`ANTES -> DEPOIS`), aplique a substituição diretamente sem gastar chamadas prévias de `Read`.
