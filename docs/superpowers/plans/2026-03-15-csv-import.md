# CSV Import Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add CSV import to the document list (creates new document) and the spreadsheet tab bar (creates new tab), with client-side parsing via a shared utility in `packages/sheet`.

**Architecture:** Move the existing CSV parser from `packages/cli` to `packages/sheet` so both CLI and frontend can share it. The frontend calls the existing cell batch REST API to write parsed data. The import dialog is a standalone component reused in both entry points.

**Tech Stack:** TypeScript, React, Radix UI (`@radix-ui/react-tabs`, `@radix-ui/react-dialog`), Node.js built-in test runner (frontend), Vitest (sheet/cli)

---

## Chunk 1: Shared CSV utilities (packages/sheet + packages/cli)

### Task 1: Move csv-parse.ts to packages/sheet

**Files:**
- Create: `packages/sheet/src/util/csv-parse.ts`
- Create: `packages/sheet/src/util/csv-parse.test.ts`
- Modify: `packages/sheet/src/index.ts`
- Delete: `packages/cli/src/util/csv-parse.ts`
- Delete: `packages/cli/test/csv-parse.test.ts`
- Modify: `packages/cli/src/commands/import.ts`
- Modify: `packages/cli/package.json`

- [ ] **Step 1: Create the shared utility file**

Copy the parser to the sheet package:

```bash
cp packages/cli/src/util/csv-parse.ts packages/sheet/src/util/csv-parse.ts
```

- [ ] **Step 2: Create the test file in packages/sheet**

`packages/sheet/src/util/csv-parse.test.ts`:

```ts
import { describe, it, expect } from 'vitest';
import { parseCsv, toColumnLabel, parseStartRef, buildCellMap } from './csv-parse.js';

describe('parseCsv', () => {
  it('parses simple CSV', () => {
    expect(parseCsv('a,b,c\n1,2,3')).toEqual([
      ['a', 'b', 'c'],
      ['1', '2', '3'],
    ]);
  });

  it('handles quoted fields with commas', () => {
    expect(parseCsv('"hello, world",b\n1,2')).toEqual([
      ['hello, world', 'b'],
      ['1', '2'],
    ]);
  });

  it('handles escaped quotes', () => {
    expect(parseCsv('"say ""hi""",b')).toEqual([['say "hi"', 'b']]);
  });

  it('handles CRLF line endings', () => {
    expect(parseCsv('a,b\r\n1,2')).toEqual([
      ['a', 'b'],
      ['1', '2'],
    ]);
  });

  it('skips trailing empty row', () => {
    expect(parseCsv('a,b\n')).toEqual([['a', 'b']]);
  });
});

describe('toColumnLabel', () => {
  it('converts 1 to A', () => { expect(toColumnLabel(1)).toBe('A'); });
  it('converts 26 to Z', () => { expect(toColumnLabel(26)).toBe('Z'); });
  it('converts 27 to AA', () => { expect(toColumnLabel(27)).toBe('AA'); });
  it('converts 52 to AZ', () => { expect(toColumnLabel(52)).toBe('AZ'); });
});

describe('parseStartRef', () => {
  it('parses A1', () => { expect(parseStartRef('A1')).toEqual({ row: 1, col: 1 }); });
  it('parses C5', () => { expect(parseStartRef('C5')).toEqual({ row: 5, col: 3 }); });
  it('parses AA10', () => { expect(parseStartRef('AA10')).toEqual({ row: 10, col: 27 }); });
  it('returns default for invalid ref', () => { expect(parseStartRef('???')).toEqual({ row: 1, col: 1 }); });
});

describe('buildCellMap', () => {
  it('builds cell references from data', () => {
    const data = [['Name', 'Score'], ['Alice', '95']];
    expect(buildCellMap(data, 1, 1)).toEqual({
      A1: { value: 'Name' }, B1: { value: 'Score' },
      A2: { value: 'Alice' }, B2: { value: '95' },
    });
  });

  it('applies start offset', () => {
    expect(buildCellMap([['Hello']], 3, 2)).toEqual({ B3: { value: 'Hello' } });
  });

  it('skips empty cells', () => {
    expect(buildCellMap([['a', '', 'c']], 1, 1)).toEqual({
      A1: { value: 'a' }, C1: { value: 'c' },
    });
  });
});
```

- [ ] **Step 3: Run the sheet tests to confirm they pass**

```bash
pnpm --filter @wafflebase/sheet test
```

Expected: all tests pass (same logic, new location)

- [ ] **Step 4: Export the functions from packages/sheet/src/index.ts**

Add at the bottom of `packages/sheet/src/index.ts`:

```ts
export { parseCsv, toColumnLabel, parseStartRef, buildCellMap } from './util/csv-parse.js';
```

- [ ] **Step 5: Add @wafflebase/sheet dependency to packages/cli/package.json**

In `packages/cli/package.json`, add to `"dependencies"`:

```json
"@wafflebase/sheet": "workspace:*"
```

- [ ] **Step 6: Update packages/cli/src/commands/import.ts to import from @wafflebase/sheet**

Find the import line:
```ts
import { parseCsv, buildCellMap, parseStartRef } from '../util/csv-parse.js';
```
Replace with:
```ts
import { parseCsv, buildCellMap, parseStartRef } from '@wafflebase/sheet';
```

- [ ] **Step 7: Delete the now-redundant CLI files**

```bash
rm packages/cli/src/util/csv-parse.ts
rm packages/cli/test/csv-parse.test.ts
```

- [ ] **Step 8: Build sheet package then verify CLI builds and tests pass**

```bash
pnpm --filter @wafflebase/sheet build
pnpm --filter @wafflebase/cli build
pnpm --filter @wafflebase/cli test
```

Expected: all pass with no TypeScript errors

- [ ] **Step 9: Commit**

```bash
git add packages/sheet/src/util/csv-parse.ts \
        packages/sheet/src/util/csv-parse.test.ts \
        packages/sheet/src/index.ts \
        packages/cli/package.json \
        packages/cli/src/commands/import.ts \
        pnpm-lock.yaml
git rm packages/cli/src/util/csv-parse.ts packages/cli/test/csv-parse.test.ts
git commit -m "refactor: move CSV parser utilities from cli to sheet package"
```

---

## Chunk 2: Frontend API helper and Import Dialog

### Task 2: batchUpdateCells API helper

**Files:**
- Create: `packages/frontend/src/api/cells.ts`
- Create: `packages/frontend/tests/api/cells.test.ts`

Note: `cells.ts` uses `import.meta.env.VITE_BACKEND_API_URL` (Vite-only). The Node test runner cannot evaluate this at module load time, so the test targets only the exported pure `chunkEntries` helper. The fetch behavior is verified in Task 7 (manual).

- [ ] **Step 1: Write the failing test**

`packages/frontend/tests/api/cells.test.ts`:

```ts
import assert from 'node:assert/strict';
import test from 'node:test';
import { chunkRecord } from '../../src/api/cells.ts';

test('chunkRecord splits into correct chunk sizes', () => {
  const record: Record<string, { value: string }> = {};
  for (let i = 0; i < 1100; i++) record[`A${i}`] = { value: `${i}` };

  const chunks = chunkRecord(record, 500);
  assert.equal(chunks.length, 3);
  assert.equal(Object.keys(chunks[0]).length, 500);
  assert.equal(Object.keys(chunks[1]).length, 500);
  assert.equal(Object.keys(chunks[2]).length, 100);
});

test('chunkRecord returns single chunk when under limit', () => {
  const record = { A1: { value: 'a' }, B1: { value: 'b' } };
  const chunks = chunkRecord(record, 500);
  assert.equal(chunks.length, 1);
  assert.deepEqual(chunks[0], record);
});

test('chunkRecord returns empty array for empty record', () => {
  assert.deepEqual(chunkRecord({}, 500), []);
});
```

- [ ] **Step 2: Run test to confirm it fails**

```bash
pnpm --filter @wafflebase/frontend test
```

Expected: FAIL — `chunkRecord` is not exported (file does not exist)

- [ ] **Step 3: Implement cells.ts**

`packages/frontend/src/api/cells.ts`:

```ts
import { fetchWithAuth } from './auth';
import { assertOk } from './http-error';

export function chunkRecord<V>(
  record: Record<string, V>,
  size: number,
): Record<string, V>[] {
  const entries = Object.entries(record);
  const chunks: Record<string, V>[] = [];
  for (let i = 0; i < entries.length; i += size) {
    chunks.push(Object.fromEntries(entries.slice(i, i + size)));
  }
  return chunks;
}

export async function batchUpdateCells(
  workspaceId: string,
  documentId: string,
  tabId: string,
  cells: Record<string, { value: string } | null>,
): Promise<void> {
  const url = `${import.meta.env.VITE_BACKEND_API_URL}/api/v1/workspaces/${workspaceId}/documents/${documentId}/tabs/${tabId}/cells`;
  for (const chunk of chunkRecord(cells, 500)) {
    const response = await fetchWithAuth(url, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ cells: chunk }),
    });
    await assertOk(response, 'Failed to import cells');
  }
}
```

- [ ] **Step 4: Run tests to confirm they pass**

```bash
pnpm --filter @wafflebase/frontend test
```

Expected: all tests pass

- [ ] **Step 5: Commit**

```bash
git add packages/frontend/src/api/cells.ts packages/frontend/tests/api/cells.test.ts
git commit -m "feat: add batchUpdateCells API helper for CSV import"
```

---

### Task 3: ImportDialog component

**Files:**
- Create: `packages/frontend/src/components/import-dialog.tsx`

The dialog has no logic worth unit testing in isolation (it is pure UI state). Integration behavior is covered by the wiring tasks. Manual verification steps are in Task 6.

- [ ] **Step 1: Create the import dialog component**

`packages/frontend/src/components/import-dialog.tsx`:

```tsx
import { useState, useRef, useCallback } from 'react';
import { parseCsv } from '@wafflebase/sheet';
import * as Tabs from '@radix-ui/react-tabs';
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogFooter,
} from '@/components/ui/dialog';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Checkbox } from '@/components/ui/checkbox';
import { cn } from '@/lib/utils';

export type ImportParams = {
  data: string[][];
  title: string;
};

type ImportDialogProps = {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  mode: 'document' | 'tab';
  onImport: (params: ImportParams) => Promise<void>;
};

function deriveNameFromSource(source: string): string {
  try {
    const url = new URL(source);
    const segments = url.pathname.split('/').filter(Boolean);
    const last = segments[segments.length - 1] ?? '';
    return last.replace(/\.[^.]+$/, '') || 'Imported';
  } catch {
    return source.replace(/\.[^.]+$/, '') || 'Imported';
  }
}

export function ImportDialog({ open, onOpenChange, mode, onImport }: ImportDialogProps) {
  const [data, setData] = useState<string[][] | null>(null);
  const [title, setTitle] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const [urlValue, setUrlValue] = useState('');
  const [, setFirstRowIsHeader] = useState(true);
  const fileInputRef = useRef<HTMLInputElement>(null);
  const isDraggingRef = useRef(false);

  const reset = useCallback(() => {
    setData(null);
    setTitle('');
    setError('');
    setLoading(false);
    setUrlValue('');
    setFirstRowIsHeader(true);
  }, []);

  const handleOpenChange = useCallback(
    (next: boolean) => {
      if (!next) reset();
      onOpenChange(next);
    },
    [reset, onOpenChange],
  );

  const loadText = useCallback((text: string, sourceName: string) => {
    setError('');
    try {
      const parsed = parseCsv(text);
      if (parsed.length === 0) {
        setError('No data found in file');
        setData(null);
        return;
      }
      setData(parsed);
      if (!title) setTitle(deriveNameFromSource(sourceName));
    } catch {
      setError('Failed to parse CSV');
      setData(null);
    }
  }, [title]);

  const handleFile = useCallback((file: File) => {
    if (!file.name.toLowerCase().endsWith('.csv')) {
      setError('Only .csv files are supported');
      return;
    }
    const reader = new FileReader();
    reader.onload = (e) => loadText(e.target?.result as string, file.name);
    reader.onerror = () => setError('Failed to read file');
    reader.readAsText(file);
  }, [loadText]);

  const handleDrop = useCallback(
    (e: React.DragEvent) => {
      e.preventDefault();
      isDraggingRef.current = false;
      const file = e.dataTransfer.files[0];
      if (file) handleFile(file);
    },
    [handleFile],
  );

  const handleUrlFetch = useCallback(async () => {
    setError('');
    setData(null);
    try {
      const response = await fetch(urlValue);
      if (!response.ok) throw new Error('fetch failed');
      const text = await response.text();
      loadText(text, urlValue);
    } catch {
      setError('Only publicly accessible URLs are supported');
    }
  }, [urlValue, loadText]);

  const handleImport = useCallback(async () => {
    if (!data || !title.trim()) return;
    setLoading(true);
    try {
      await onImport({ data, title: title.trim() });
      handleOpenChange(false);
    } catch (e) {
      setError(e instanceof Error ? e.message : 'Import failed');
    } finally {
      setLoading(false);
    }
  }, [data, title, onImport, handleOpenChange]);

  const titleLabel = mode === 'document' ? 'Document title' : 'Tab name';

  return (
    <Dialog open={open} onOpenChange={handleOpenChange}>
      <DialogContent className="sm:max-w-md">
        <DialogHeader>
          <DialogTitle>Import</DialogTitle>
        </DialogHeader>

        <Tabs.Root defaultValue="file" className="flex flex-col gap-4">
          <Tabs.List className="flex border-b">
            {(['file', 'url'] as const).map((tab) => (
              <Tabs.Trigger
                key={tab}
                value={tab}
                className={cn(
                  'px-4 py-2 text-sm capitalize border-b-2 -mb-px transition-colors',
                  'data-[state=active]:border-primary data-[state=active]:text-foreground',
                  'data-[state=inactive]:border-transparent data-[state=inactive]:text-muted-foreground',
                )}
              >
                {tab === 'file' ? 'File' : 'URL'}
              </Tabs.Trigger>
            ))}
          </Tabs.List>

          <Tabs.Content value="file">
            <div
              className={cn(
                'flex flex-col items-center justify-center gap-2 rounded-lg border-2 border-dashed p-8 text-center transition-colors cursor-pointer',
                data ? 'border-primary bg-primary/5' : 'border-muted-foreground/25 hover:border-muted-foreground/50',
              )}
              onDragOver={(e) => { e.preventDefault(); isDraggingRef.current = true; }}
              onDragLeave={() => { isDraggingRef.current = false; }}
              onDrop={handleDrop}
              onClick={() => fileInputRef.current?.click()}
            >
              <input
                ref={fileInputRef}
                type="file"
                accept=".csv"
                className="hidden"
                onChange={(e) => { const f = e.target.files?.[0]; if (f) handleFile(f); }}
              />
              {data ? (
                <p className="text-sm text-primary font-medium">
                  {data.length} rows loaded
                </p>
              ) : (
                <>
                  <p className="text-sm text-muted-foreground">Drag and drop a file, or click to browse</p>
                  <p className="text-xs text-muted-foreground">.csv supported</p>
                </>
              )}
            </div>
          </Tabs.Content>

          <Tabs.Content value="url" className="flex flex-col gap-2">
            <div className="flex gap-2">
              <Input
                placeholder="https://example.com/data.csv"
                value={urlValue}
                onChange={(e) => setUrlValue(e.target.value)}
                onKeyDown={(e) => { if (e.key === 'Enter') handleUrlFetch(); }}
              />
              <Button variant="outline" onClick={handleUrlFetch} disabled={!urlValue.trim()}>
                Load
              </Button>
            </div>
            {data && (
              <p className="text-sm text-primary font-medium">{data.length} rows loaded</p>
            )}
          </Tabs.Content>
        </Tabs.Root>

        {error && <p className="text-sm text-destructive">{error}</p>}

        <div className="flex flex-col gap-3">
          <div className="flex flex-col gap-1.5">
            <Label>{titleLabel}</Label>
            <Input
              value={title}
              onChange={(e) => setTitle(e.target.value)}
              placeholder={titleLabel}
            />
          </div>
          <div className="flex items-center gap-2">
            <Checkbox
              id="first-row-header"
              defaultChecked
              onCheckedChange={(v) => setFirstRowIsHeader(!!v)}
            />
            <Label htmlFor="first-row-header" className="font-normal cursor-pointer">
              First row is header
            </Label>
          </div>
        </div>

        <DialogFooter>
          <Button variant="outline" onClick={() => handleOpenChange(false)}>
            Cancel
          </Button>
          <Button onClick={handleImport} disabled={!data || !title.trim() || loading}>
            {loading ? 'Importing…' : 'Import'}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

- [ ] **Step 2: Verify the TypeScript compiles**

```bash
pnpm --filter @wafflebase/frontend exec tsc --noEmit
```

Expected: no errors

- [ ] **Step 3: Commit**

```bash
git add packages/frontend/src/components/import-dialog.tsx
git commit -m "feat: add ImportDialog component for CSV file and URL import"
```

---

## Chunk 3: Frontend wiring

### Task 4: Tab bar — add Import menu item

**Files:**
- Modify: `packages/frontend/src/components/tab-bar.tsx`

- [ ] **Step 1: Add DropdownMenuSeparator to the import list and onImportTab to TabBarProps**

In `packages/frontend/src/components/tab-bar.tsx`:

1. Add `DropdownMenuSeparator` to the existing import from `@/components/ui/dropdown-menu`:

```ts
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
```

2. Add `IconFileImport` to the tabler icons import:

```ts
import { IconPlus, IconTable, IconDatabase, IconFileImport } from "@tabler/icons-react";
```

3. Add `onImportTab` to `TabBarProps`:

```ts
type TabBarProps = {
  tabs: TabMeta[];
  activeTabId: string;
  onSelectTab: (tabId: string) => void;
  onAddTab: (type: TabType) => void;
  onRenameTab: (tabId: string, name: string) => boolean;
  onDeleteTab: (tabId: string) => void;
  onMoveTab?: (fromIndex: number, toIndex: number) => void;
  onImportTab?: () => void;
};
```

4. Destructure `onImportTab` in the `TabBar` function signature.

5. Add separator and menu item inside `DropdownMenuContent`, after the `"New DataSource"` item:

```tsx
<DropdownMenuSeparator />
<DropdownMenuItem onClick={() => onImportTab?.()}>
  <IconFileImport className="size-4" />
  Import...
</DropdownMenuItem>
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
pnpm --filter @wafflebase/frontend exec tsc --noEmit
```

Expected: no errors

- [ ] **Step 3: Commit**

```bash
git add packages/frontend/src/components/tab-bar.tsx
git commit -m "feat: add Import... menu item to tab bar dropdown"
```

---

### Task 5: Document list — Import button

**Files:**
- Modify: `packages/frontend/src/app/documents/document-list.tsx`

- [ ] **Step 1: Add import state and handler to DocumentList**

In `packages/frontend/src/app/documents/document-list.tsx`:

1. Add imports at the top:

```ts
import { useState, useCallback } from 'react';
import { ImportDialog, type ImportParams } from '@/components/import-dialog';
import { batchUpdateCells } from '@/api/cells';
import { buildCellMap } from '@wafflebase/sheet';
```

Also add `useCallback` to the existing React import line (which currently imports `FormEvent, MouseEvent, useState`).

2. Inside the `DocumentList` component, add import dialog state:

```ts
const [importOpen, setImportOpen] = useState(false);
```

3. Add the `handleImport` function (place it alongside the other mutation callbacks):

```ts
const handleImport = useCallback(
  async ({ data, title }: ImportParams) => {
    const doc = await (workspaceId
      ? createWorkspaceDocument(workspaceId, { title })
      : createDocument({ title }));

    const cells = buildCellMap(data, 1, 1);
    await batchUpdateCells(doc.workspaceId, doc.id, 'tab-1', cells);

    navigate(`/${doc.id}`);

    if (workspaceId) {
      queryClient.invalidateQueries({ queryKey: ['workspaces', workspaceId, 'documents'] });
    } else {
      queryClient.invalidateQueries({ queryKey: ['documents'] });
    }
  },
  [workspaceId, navigate, queryClient],
);
```

4. Add the `"Import..."` button to the toolbar, left of the `"New Document"` button. Find the `"New Document"` button and add before it:

```tsx
<Button variant="outline" onClick={() => setImportOpen(true)}>
  Import...
</Button>
```

5. Add `<ImportDialog>` at the bottom of the returned JSX (before the closing tag):

```tsx
<ImportDialog
  open={importOpen}
  onOpenChange={setImportOpen}
  mode="document"
  onImport={handleImport}
/>
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
pnpm --filter @wafflebase/frontend exec tsc --noEmit
```

Expected: no errors

- [ ] **Step 3: Commit**

```bash
git add packages/frontend/src/app/documents/document-list.tsx
git commit -m "feat: add Import... button to document list for CSV import"
```

---

### Task 6: Document editor — wire Import to DocumentLayout

**Files:**
- Modify: `packages/frontend/src/app/documents/document-detail.tsx`

- [ ] **Step 1: Add imports to document-detail.tsx**

Add at the top:

```ts
import { ImportDialog, type ImportParams } from '@/components/import-dialog';
import { batchUpdateCells } from '@/api/cells';
import { buildCellMap } from '@wafflebase/sheet';
```

- [ ] **Step 2: Add import dialog state inside DocumentLayout**

Inside the `DocumentLayout` function body, alongside existing `useState` declarations:

```ts
const [importOpen, setImportOpen] = useState(false);
```

- [ ] **Step 3: Add handleImportTab callback inside DocumentLayout**

```ts
const handleImportTab = useCallback(
  async ({ data, title }: ImportParams) => {
    if (!activeTabId || !documentData || !doc) return;

    // Write cells to the current active tab.
    // Uses direct API calls (not createDocumentMutation) to control navigation timing.
    const cells = buildCellMap(data, 1, 1);
    await batchUpdateCells(
      documentData.workspaceId,
      documentId,
      activeTabId,
      cells,
    );

    // Rename tab using existing utilities (handles name uniqueness)
    const root = doc.getRoot();
    const uniqueName = getUniqueTabName(root.tabs, title, title);
    handleRenameTab(activeTabId, uniqueName);
  },
  [documentData, documentId, activeTabId, doc, handleRenameTab],
);
```

- [ ] **Step 4: Wire onImportTab to TabBar and add ImportDialog**

1. Pass the callback to `TabBar`:

```tsx
<TabBar
  ...existing props...
  onImportTab={() => setImportOpen(true)}
/>
```

2. Add `<ImportDialog>` anywhere inside the `DocumentLayout` return (alongside other dialogs):

```tsx
<ImportDialog
  open={importOpen}
  onOpenChange={setImportOpen}
  mode="tab"
  onImport={handleImportTab}
/>
```

- [ ] **Step 5: Verify TypeScript compiles**

```bash
pnpm --filter @wafflebase/frontend exec tsc --noEmit
```

Expected: no errors

- [ ] **Step 6: Commit**

```bash
git add packages/frontend/src/app/documents/document-detail.tsx
git commit -m "feat: wire CSV import to DocumentLayout tab bar"
```

---

### Task 7: End-to-end manual verification

- [ ] **Step 1: Start the dev environment**

```bash
docker compose up -d
pnpm dev
```

Open http://localhost:5173

- [ ] **Step 2: Test import from document list**

1. Navigate to the document list
2. Click `"Import..."` — the dialog should open
3. Switch to **File** tab, drop or select a `.csv` file
4. Confirm row count shows, title defaults to filename
5. Click `"Import"` — spinner appears, then navigates to the new document
6. Verify the spreadsheet contains the CSV data starting at A1

- [ ] **Step 3: Test import from tab bar**

1. Open any document
2. Click the `+` tab bar button — menu shows `New Sheet`, `New DataSource`, separator, `Import...`
3. Click `Import...` — dialog opens (no document title field, shows `"Tab name"`)
4. Load a CSV file → confirm row count
5. Click `"Import"` — new tab appears with CSV data

- [ ] **Step 4: Test URL import**

1. Open the Import dialog, switch to **URL** tab
2. Enter a public CSV URL (e.g. a raw GitHub gist `.csv`)
3. Click `Load` — rows load
4. Click `Import` — data appears in sheet

- [ ] **Step 5: Test error cases**

- Load a non-CSV file → error message `"Only .csv files are supported"`
- Load an empty CSV → error message `"No data found in file"`
- Enter a URL that returns CORS error → `"Only publicly accessible URLs are supported"`
- Leave title empty → Import button stays disabled

- [ ] **Step 6: Run verification gate**

```bash
pnpm verify:fast
```

Expected: lint and unit tests pass
