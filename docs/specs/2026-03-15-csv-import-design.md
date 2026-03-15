---
title: csv-import
target-version: 0.2.0
---

# CSV Import

## Summary

Add CSV import to two entry points: the document list and the spreadsheet editor's tab bar. Parsing happens client-side; data is written through the existing cell batch REST API. The CSV parser utility currently living in `packages/cli` is moved to `packages/sheet` so both CLI and frontend can share it.

## Goals / Non-Goals

**Goals**
- Import CSV from the document list → create a new document
- Import CSV from the tab bar `+` menu → create a new tab
- Support file upload (`.csv`) and publicly accessible URLs
- Move the CSV parser from `packages/cli` to `packages/sheet`

**Non-Goals**
- XLS / XLSX support (deferred)
- Server-side parsing or file upload endpoint
- Data preview before import
- Advanced parsing options (delimiter, encoding, etc.)

## Proposal Details

### 1. Move shared CSV utilities to `packages/sheet`

Move the four functions from `packages/cli/src/util/csv-parse.ts` to `packages/sheet/src/util/csv-parse.ts`.

| Function | Purpose |
|----------|---------|
| `parseCsv(text)` | CSV text → 2D string array |
| `toColumnLabel(col)` | 1-based column number → label (1 → A) |
| `parseStartRef(ref)` | `"A1"` → `{row, col}` |
| `buildCellMap(data, row, col)` | 2D array → cell map for batch API |

- Add exports to `packages/sheet/src/index.ts`
- Add `@wafflebase/sheet: workspace:*` to `packages/cli/package.json`
- Delete `packages/cli/src/util/csv-parse.ts`; update `src/commands/import.ts` to import from `@wafflebase/sheet`
- **Build order**: pnpm workspace resolves `sheet → cli` automatically. `pnpm sheet build` must complete before any CLI build (same as the existing `pnpm verify:self` order).

### 2. Cells batch API helper (`packages/frontend`)

**New file**: `src/api/cells.ts`

```ts
export async function batchUpdateCells(
  workspaceId: string,
  documentId: string,
  tabId: string,
  cells: Record<string, { value: string } | null>,
): Promise<void>
```

Endpoint: `PATCH /api/v1/workspaces/:wid/documents/:did/tabs/:tid/cells`

`Document.workspaceId` is typed as `string` (non-optional), so no undefined guard is needed.

### 3. Import dialog (`packages/frontend`)

**New component**: `src/components/import-dialog.tsx`

Tab UI uses `@radix-ui/react-tabs` (already in `packages/frontend/package.json`).

```ts
type ImportDialogProps = {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  mode: 'document' | 'tab';
  onImport: (params: ImportParams) => Promise<void>;
};

type ImportParams = {
  data: string[][];   // parseCsv result
  title: string;      // document or tab name
};
```

Tab layout:
- **File** — drag-and-drop area + file picker button (`.csv` only); reads text with `FileReader`
- **URL** — text input + `fetch()`; shows inline error on CORS failure

Shared UI:
- Name field: label is `"Document title"` when `mode='document'`, `"Tab name"` when `mode='tab'`; default value is the filename or the last path segment of the URL
- "First row is header" checkbox (default on; dialog-local state only — not included in `ImportParams`, reserved for future use)
- "Import" button: disabled when no data is loaded; shows spinner and stays disabled during upload

Error messages:
- Parse failure → `"Failed to parse CSV"`
- URL CORS failure → `"Only publicly accessible URLs are supported"`
- Empty file → `"No data found in file"`

### 4. Entry point wiring

#### Document list (`src/app/documents/document-list.tsx`)
- Add an `"Import..."` button to the left of the existing `"New Document"` button
- Click opens `ImportDialog` with `mode='document'`
- `onImport`: call the existing `createDocumentMutation` (workspace/non-workspace branch already handled) → once the document is created, call `batchUpdateCells` with the new document's `workspaceId` and `id` in 500-cell chunks → navigate to `/:docId`. **Important**: the standard `onSuccess` handler navigates immediately; the import handler must defer navigation until after the batch upload completes.

#### Tab bar (`src/components/tab-bar.tsx`)
- Add `DropdownMenuSeparator` to the existing `@/components/ui/dropdown-menu` import
- Add `DropdownMenuSeparator` + `DropdownMenuItem "Import..."` below `"New DataSource"`
- Add `onImportTab?: () => void` to `TabBarProps`

#### Document editor (`src/app/documents/document-detail.tsx` — `DocumentLayout`)
- Add `ImportDialog` open state and handler inside `DocumentLayout` (not `sheet-view.tsx` — `workspaceId` comes from `documentData.workspaceId`)
- Wire `TabBar`'s `onImportTab` to open the dialog
- `onImport`: call `batchUpdateCells(documentData.workspaceId, documentId, activeTabId, cells)` → rename the tab using the existing `handleRenameTab` callback and `getUniqueTabName` / `isTabNameTaken` utilities

### 5. Batch upload logic

```
parseCsv(text) → string[][]
→ buildCellMap(data, 1, 1) → Record<string, {value: string}>
→ split into 500-cell chunks
→ for each chunk: batchUpdateCells(...)
```

### 6. File change summary

| Package | File | Change |
|---------|------|--------|
| `sheet` | `src/util/csv-parse.ts` | New (moved from CLI) |
| `sheet` | `src/index.ts` | Add exports |
| `cli` | `package.json` | Add `@wafflebase/sheet` dependency |
| `cli` | `src/util/csv-parse.ts` | Delete |
| `cli` | `src/commands/import.ts` | Update import path to `@wafflebase/sheet` |
| `frontend` | `src/api/cells.ts` | New — `batchUpdateCells` |
| `frontend` | `src/components/import-dialog.tsx` | New |
| `frontend` | `src/components/tab-bar.tsx` | Add Import menu item + `onImportTab` callback |
| `frontend` | `src/app/documents/document-list.tsx` | Add Import button + dialog |
| `frontend` | `src/app/documents/document-detail.tsx` | Wire Import in `DocumentLayout` |

## Risks and Mitigation

| Risk | Mitigation |
|------|-----------|
| URL blocked by CORS | Show `"Only publicly accessible URLs are supported"`; server proxy deferred to v2 |
| Large CSV straining browser memory | 500-cell chunked upload; streaming considered for future |
| CLI build broken after move | Sheet package builds first; existing CLI tests verify correctness |
| Tab name collision | Reuse existing `getUniqueTabName` / `isTabNameTaken` |
