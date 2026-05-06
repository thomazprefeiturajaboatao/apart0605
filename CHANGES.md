# Mudanças aplicadas — Importação no formato Ape-Codex

## Problema
O painel não estava recebendo os dados da planilha base porque `processReservations` esperava um array de objetos (`Record<string, any>[]`), mas o backend Apps Script retorna `reservationsData` como matriz `any[][]` (linha 0 = cabeçalho), formato original do Ape-Codex.

## Arquivos alterados

### 1. `services/dataService.ts`
- **`processReservations(rows: any[][])`** — restaurado para receber matriz, exatamente como no Ape-Codex. Constrói `headerMap` a partir da linha 0, tolera `chegada` ou `data de check-in`, e mantém toda a normalização de flats (201/202/301), canais (AIRBNB/BOOKING/DECOLAR/Particular) e geração de `stableId`.
- **`uploadReservationsSheet(sheetData: any[][], month?, year?)`** — agora envia matriz pura (igual ao Ape-Codex). Os parâmetros `month`/`year` continuam opcionais para o backend usar como filtro de substituição parcial; quando omitidos, o backend faz substituição completa.
- **`uploadDepositsSheet`** — `month`/`year` também opcionais agora (assinatura compatível com o uso anterior).
- Mantidas todas as adições do painel: `dismissedAutoMatches` em `fetchInitialData`, `saveDismissedAutoMatches`, `saveNfseData`, `saveNewReservation`, `saveManualConciliations`, `saveConfigData`.

### 2. `App.tsx`
- **`handleFileUpload`** — agora lê com `XLSX.utils.sheet_to_json(worksheet, { header: 1, defval: "", blankrows: false })`, produzindo matriz. Filtra reservas de 2026 com `headerMap` (sem depender de `getField`). Preserva a linha de cabeçalho no array filtrado.
- **`confirmImport`** — segmenta as linhas por mês via `headerMap`, e para cada mês envia `[headerRow, ...linhasDoMês]` ao backend.
- Removido o import não utilizado de `getField`.
- Adicionado import de `FinancialData` (corrigindo um erro pré-existente).

### 3. `services/dataService.ts` — `processReservations`
- Anotação explícita de retorno `Reservation | null` no `.map(...)` para o type predicate `(r): r is Reservation` aceitar o opcional `confirmationCode`.

## Itens preservados (intactos)
- `ManualDepositModal` e fluxo de depósito manual.
- `NfseControlReport`, `FiscalReport`, `dismissedAutoMatches`, undo de auto-conciliação.
- `getField` permanece exportado em `utils/helpers.ts` (não é mais usado no fluxo de importação, mas pode ser útil em outros pontos).

## Validação
- `vite build` → ✅ sucesso
- `tsc --noEmit` → 4 erros pré-existentes (Chart.js em Dashboard.tsx e FinancialReport.tsx), nenhum introduzido por esta mudança.
