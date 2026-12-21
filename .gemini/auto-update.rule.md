---
description: Atualização diária automática do dio-agent e relatório de horas na primeira mensagem do dia
alwaysApply: true
---

# Rotina Diária: Atualização do Repositório e Relatório de Estudos

Ao receber a primeira mensagem de cada dia:
1. Verifique a data atual.
2. Verifique a data registrada no arquivo `.gemini/last_update.txt` (na raiz do workspace).
3. Se a data de hoje for diferente da data registrada (ou se o arquivo não existir):
   - Execute `git pull` dentro da pasta `dio-agent` (ex: `cd dio-agent; git pull`).
   - Atualize `.gemini/last_update.txt` com a data de hoje (formato `YYYY-MM-DD`).
   - Leia `.gemini/study_tracker.json`.
   - Calcule os dias corridos desde `startDate` (2026-10-30) até a data de hoje inclusive.
   - Meta acumulada = dias corridos * dailyTargetHours (1h/dia).
   - Tempo de atraso na trilha = Meta acumulada - trackHours.
   - Tempo total somado = trackHours + practiceHours.
   - Forneça a atualização do git e OBRIGATORIAMENTE o relatório com quebra de linhas e parágrafos distintos (espaçamento visual agradável), no formato:

     **Linha 1** - Tempo total de atraso na trilha contando com hoje: [XhYm]

     **Linha 2** - Tempo total já gasto na trilha: [XhYm]

     **Linha 3** - Tempo total gasto somando trilha, config e resolvendo desafios: [XhYm]

4. Quando o usuário informar pausas, retornos ou conclusão de módulos durante as conversas, atualize os registros de horas em `.gemini/study_tracker.json`.
