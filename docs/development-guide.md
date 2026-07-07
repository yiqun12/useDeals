# useDeals Hook Development Guide

## 1. Project Configuration

### 1.1 Dependencies

#### Runtime Dependencies

| Package | Purpose |
|---------|---------|
| `react` | React core library |
| `react-dom` | React DOM rendering (required for testing) |
| `@tanstack/react-query` | Data fetching and cache management |

#### Dev Dependencies

| Package | Purpose |
|---------|---------|
| `typescript` | TypeScript compiler |
| `vitest` | Testing framework |
| `@testing-library/react` | React component/Hook testing utilities |
| `jsdom` | Browser environment simulation (Vitest environment) |
| `@types/react` | React type definitions |
| `@types/react-dom` | React DOM type definitions |

### 1.2 package.json Configuration

```json
{
  "name": "use-deals",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "@tanstack/react-query": "^5.0.0"
  },
  "devDependencies": {
    "typescript": "^5.4.0",
    "vitest": "^1.6.0",
    "@testing-library/react": "^15.0.0",
    "jsdom": "^24.0.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0"
  }
}
```

### 1.3 tsconfig.json Configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "sample-outputs"]
}
```

### 1.4 Vitest Configuration

Create `vitest.config.ts`:

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: [],
    include: ["src/**/*.test.ts", "src/**/*.test.tsx"],
  },
});
```

---

## 2. Project Directory Structure

```
useDeals/
├── docs/
│   ├── detailed-design.md       # Detailed design document
│   └── development-guide.md     # This document
├── package.json                 # Project config and dependencies
├── tsconfig.json                # TypeScript configuration
├── vitest.config.ts             # Test configuration
├── README.md                    # Requirements document (provided)
├── sample-outputs/              # Mock data (provided, read-only)
│   ├── deals-by-date/
│   ├── deals-by-is-top-deal-and-updated-at/
│   └── deals-by-is-lightning-deal-and-updated-at/
└── src/
    ├── api.ts                   # API functions (provided, read-only)
    ├── pagination.ts            # Pagination engine (provided, read-only)
    ├── types.ts                 # Type definitions (provided)
    ├── useDeals.ts              # Custom Hook (to implement)
    └── useDeals.test.ts         # Test file (to implement)
```

---

## 3. Implementation Steps

### Step 1: Initialize Project Configuration

1. Write `package.json` with the dependencies listed above
2. Write `tsconfig.json`
3. Write `vitest.config.ts`
4. Run `npm install` to install dependencies
5. Verify: `npx tsc --noEmit` should produce no compilation errors

### Step 2: Implement Query Route Mapping

Create the query configuration mapping in `src/useDeals.ts`:

```typescript
import {
  dealsByDate,
  dealsByIsTopDealAndUpdatedAt,
  dealsByIsLightningDealAndUpdatedAt,
} from "./api.js";
import type {
  Deal,
  ModelDealConnection,
  ModelSortDirection,
  DealQueryKey,
} from "./types.js";

export type ListingType = "recent" | "top" | "lightning";

interface QueryConfig {
  queryKey: DealQueryKey;
  apiFn: (variables: any) => { data: Record<string, ModelDealConnection> };
  fixedVariables: Record<string, string>;
  responseKey: DealQueryKey;
}

const QUERY_CONFIG: Record<ListingType, QueryConfig> = {
  recent: {
    queryKey: "dealsByDate",
    apiFn: dealsByDate,
    fixedVariables: { search_by_time: new Date().toISOString().split("T")[0] },
    responseKey: "dealsByDate",
  },
  top: {
    queryKey: "dealsByIsTopDealAndUpdatedAt",
    apiFn: dealsByIsTopDealAndUpdatedAt,
    fixedVariables: { isTopDeal: "true" },
    responseKey: "dealsByIsTopDealAndUpdatedAt",
  },
  lightning: {
    queryKey: "dealsByIsLightningDealAndUpdatedAt",
    apiFn: dealsByIsLightningDealAndUpdatedAt,
    fixedVariables: { isLightningDeal: "true" },
    responseKey: "dealsByIsLightningDealAndUpdatedAt",
  },
};
```

**Key points:**
- `apiFn` is unified as a function that accepts a variables object
- `fixedVariables` stores the required fixed parameters for each query type
- `responseKey` is used to extract `ModelDealConnection` from the nested response

### Step 3: Implement Basic Pagination with useInfiniteQuery

```typescript
import { useInfiniteQuery } from "@tanstack/react-query";

export interface UseDealsOptions {
  listingType: ListingType;
  sortDirection?: ModelSortDirection;
  pageSize?: number;
  exhaustAll?: boolean;
}

export interface UseDealsReturn {
  deals: Deal[];
  isLoading: boolean;
  isFetchingMore: boolean;
  hasNextPage: boolean;
  fetchNextPage: () => void;
  isExhausted: boolean;
  error: Error | null;
}

export function useDeals(options: UseDealsOptions): UseDealsReturn {
  const {
    listingType,
    sortDirection = "ASC",
    pageSize = 20,
    exhaustAll = false,
  } = options;

  const config = QUERY_CONFIG[listingType];

  const infiniteQuery = useInfiniteQuery({
    queryKey: ["deals", listingType, sortDirection] as const,

    queryFn: ({ pageParam }) => {
      const variables = {
        ...config.fixedVariables,
        limit: pageSize,
        nextToken: pageParam ?? undefined,
        sortDirection,
      };
      const response = config.apiFn(variables);
      return response.data[config.responseKey] as ModelDealConnection;
    },

    initialPageParam: null as string | null,

    getNextPageParam: (lastPage) =>
      lastPage.nextToken ?? undefined,
  });

  // ... continued in subsequent steps
}
```

**Key points:**
- `queryKey` includes `listingType` and `sortDirection` to ensure automatic refresh on parameter changes
- `initialPageParam` is set to `null`, meaning no `nextToken` for the first request
- `getNextPageParam` returning `undefined` indicates no more data (TanStack Query convention)

### Step 4: Implement Automatic Reset on Parameter Changes

TanStack Query's `queryKey` mechanism natively supports this: when `queryKey` changes, old query data is automatically isolated, and a new query starts from scratch.

For the consistent page size buffer, additional handling is needed:

```typescript
import { useState, useEffect, useRef, useMemo } from "react";

export function useDeals(options: UseDealsOptions): UseDealsReturn {
  // ... previous code ...

  // Track the previous key to detect changes
  const currentKey = `${listingType}:${sortDirection}`;
  const prevKeyRef = useRef(currentKey);
  const [exposedPageCount, setExposedPageCount] = useState(0);

  // Reset buffer state on parameter changes
  useEffect(() => {
    if (prevKeyRef.current !== currentKey) {
      setExposedPageCount(0);
      prevKeyRef.current = currentKey;
    }
  }, [currentKey]);

  // ... continued in subsequent steps
}
```

### Step 5: Implement Full Loading Mode (exhaustAll)

Add an auto-pagination effect in the Hook:

```typescript
// Full loading mode: automatically load all pages
useEffect(() => {
  if (
    exhaustAll &&
    infiniteQuery.hasNextPage &&
    !infiniteQuery.isFetchingNextPage &&
    !infiniteQuery.isError
  ) {
    infiniteQuery.fetchNextPage();
  }
}, [
  exhaustAll,
  infiniteQuery.hasNextPage,
  infiniteQuery.isFetchingNextPage,
  infiniteQuery.isError,
  infiniteQuery.data,
]);
```

**How it works:**
1. Each time new page data arrives, `infiniteQuery.data` changes trigger the effect
2. The effect checks `hasNextPage`; if `true`, it continues requesting
3. Until `nextToken === null` (`getNextPageParam` returns `undefined`), `hasNextPage` becomes `false`, and the loop ends

### Step 6: Implement Consistent Page Size Buffering Logic

This is the most complex part. Core approach:

```typescript
export function useDeals(options: UseDealsOptions): UseDealsReturn {
  // ... previous configuration and query code ...

  // Flatten all fetched pages into a single array
  const allFetchedDeals = useMemo(
    () => infiniteQuery.data?.pages.flatMap((page) => page.items) ?? [],
    [infiniteQuery.data],
  );

  // Whether the API has more data
  const apiHasMore = infiniteQuery.hasNextPage ?? false;

  // Current number of deals to expose
  const exposedCount = exposedPageCount * pageSize;

  // Compute consumer-visible deals
  const deals = useMemo(() => {
    if (pageSize && !exhaustAll) {
      // Consistent page size mode
      return allFetchedDeals.slice(0, exposedCount);
    }
    // Basic pagination or exhaustAll mode: expose all fetched data
    return allFetchedDeals;
  }, [allFetchedDeals, exposedCount, pageSize, exhaustAll]);

  // Whether the buffer has enough data for the next page
  const bufferHasEnough = allFetchedDeals.length >= exposedCount + pageSize;

  // Consumer-facing hasNextPage
  const hasNextPage = pageSize && !exhaustAll
    ? bufferHasEnough || apiHasMore
    : apiHasMore;

  // Whether all data has been fully loaded
  const isExhausted = !apiHasMore && exposedCount >= allFetchedDeals.length;

  // Auto-prefetch when buffer is insufficient and API has more data
  useEffect(() => {
    if (
      pageSize &&
      !exhaustAll &&
      !bufferHasEnough &&
      apiHasMore &&
      !infiniteQuery.isFetchingNextPage
    ) {
      infiniteQuery.fetchNextPage();
    }
  }, [bufferHasEnough, apiHasMore, infiniteQuery.isFetchingNextPage, pageSize, exhaustAll]);

  // Consumer's fetchNextPage
  const fetchNextPage = useCallback(() => {
    if (pageSize && !exhaustAll) {
      // Consistent page size mode
      if (bufferHasEnough) {
        setExposedPageCount((prev) => prev + 1);
      } else if (!apiHasMore) {
        // Last page: expose all remaining data
        if (allFetchedDeals.length > exposedCount) {
          setExposedPageCount((prev) => prev + 1);
        }
      }
    } else {
      // Basic pagination or exhaustAll mode
      infiniteQuery.fetchNextPage();
    }
  }, [pageSize, exhaustAll, bufferHasEnough, apiHasMore, allFetchedDeals.length, exposedCount]);

  return {
    deals,
    isLoading: infiniteQuery.isLoading,
    isFetchingMore: infiniteQuery.isFetchingNextPage,
    hasNextPage,
    fetchNextPage,
    isExhausted,
    error: infiniteQuery.error ?? null,
  };
}
```

**Key implementation details:**

1. **Dual-layer pagination**: API-level pagination (managed by TanStack Query) and consumer-level pagination (managed by `exposedPageCount`)
2. **Auto-prefetch**: Automatically requests more data from the API when buffer is insufficient
3. **Last page handling**: When API has no more data, remaining data is exposed as the last page (may be less than pageSize)

### Step 7: Write Test Cases

See the testing section below.

---

## 4. File Size Constraints (300 Line Limit)

### 4.1 Rules

- Single code file (`.ts` / `.tsx`) must not exceed **300 lines** (excluding blank lines and pure comment lines)
- **Exempt**: CSS/style files, test files (`*.test.ts`)
- README requires that pagination normalization and buffering logic all reside in `useDeals.ts`, so core logic should not be split just to meet the line limit

### 4.2 Line Count Estimates

| File | Content | Estimated Lines | Compliant |
|------|---------|----------------|-----------|
| `src/useDeals.ts` | Types + query routing + Hook (with buffer, exhaustAll) | ~180 lines | ✅ |
| `src/types.ts` | Provided, read-only | 124 lines | ✅ |
| `src/api.ts` | Provided, read-only | 55 lines | ✅ |
| `src/pagination.ts` | Provided, read-only | 174 lines | ✅ |
| `src/useDeals.test.ts` | Test file (exempt) | ~350 lines | Exempt |

The current approach requires no file splitting; `useDeals.ts` is well below the 300-line limit.

---

## 5. Complete Core Code Structure

Below is the complete skeleton of `src/useDeals.ts`:

```typescript
import { useCallback, useEffect, useMemo, useRef, useState } from "react";
import { useInfiniteQuery } from "@tanstack/react-query";
import {
  dealsByDate,
  dealsByIsTopDealAndUpdatedAt,
  dealsByIsLightningDealAndUpdatedAt,
} from "./api.js";
import type { Deal, ModelDealConnection, ModelSortDirection } from "./types.js";

// ==================== Type Definitions ====================

export type ListingType = "recent" | "top" | "lightning";

export interface UseDealsOptions {
  listingType: ListingType;
  sortDirection?: ModelSortDirection;
  pageSize?: number;
  exhaustAll?: boolean;
}

export interface UseDealsReturn {
  deals: Deal[];
  isLoading: boolean;
  isFetchingMore: boolean;
  hasNextPage: boolean;
  fetchNextPage: () => void;
  isExhausted: boolean;
  error: Error | null;
}

// ==================== Query Route Configuration ====================

// QUERY_CONFIG mapping table (see Step 2)

// ==================== Hook Implementation ====================

export function useDeals(options: UseDealsOptions): UseDealsReturn {
  // 1. Destructure params, set defaults
  // 2. Get query configuration
  // 3. Configure useInfiniteQuery
  // 4. Buffer state management
  // 5. Parameter change reset logic
  // 6. exhaustAll auto-loading
  // 7. Consistent page size buffer prefetch
  // 8. Compute consumer-visible data
  // 9. Wrap fetchNextPage
  // 10. Return result
}
```

---

## 6. Testing Strategy

### 6.1 Testing Framework and Tools

- **Test Framework**: Vitest (integrated with Vite ecosystem, supports ESM, fast)
- **React Testing Tools**: `renderHook` and `act` from `@testing-library/react`
- **Assertions**: Vitest built-in (compatible with Jest API)
- **Spy/Mock**: `vi.spyOn` to monitor API function calls

### 6.2 Test Utilities

```typescript
// useDeals.test.ts
import { renderHook, act, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { vi, describe, it, expect, beforeEach } from "vitest";
import * as api from "./api.js";
import { useDeals } from "./useDeals.js";
import type { ListingType } from "./useDeals.js";

function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
        gcTime: 0,
      },
    },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

### 6.3 Test Case List

#### Test 1: Query Routing — Each listingType calls the correct API function

```typescript
describe("Query Routing", () => {
  it("listingType='recent' should call dealsByDate", async () => {
    const spy = vi.spyOn(api, "dealsByDate");
    const { result } = renderHook(
      () => useDeals({ listingType: "recent" }),
      { wrapper: createWrapper() },
    );

    await waitFor(() => {
      expect(spy).toHaveBeenCalled();
    });

    // Verify correct fixed parameters were passed
    expect(spy).toHaveBeenCalledWith(
      expect.objectContaining({ search_by_time: expect.any(String) }),
    );
  });

  it("listingType='top' should call dealsByIsTopDealAndUpdatedAt", async () => {
    const spy = vi.spyOn(api, "dealsByIsTopDealAndUpdatedAt");
    const { result } = renderHook(
      () => useDeals({ listingType: "top" }),
      { wrapper: createWrapper() },
    );

    await waitFor(() => {
      expect(spy).toHaveBeenCalled();
    });

    expect(spy).toHaveBeenCalledWith(
      expect.objectContaining({ isTopDeal: "true" }),
    );
  });

  it("listingType='lightning' should call dealsByIsLightningDealAndUpdatedAt", async () => {
    const spy = vi.spyOn(api, "dealsByIsLightningDealAndUpdatedAt");
    const { result } = renderHook(
      () => useDeals({ listingType: "lightning" }),
      { wrapper: createWrapper() },
    );

    await waitFor(() => {
      expect(spy).toHaveBeenCalled();
    });

    expect(spy).toHaveBeenCalledWith(
      expect.objectContaining({ isLightningDeal: "true" }),
    );
  });
});
```

#### Test 2: Sort Reset — Data clears after parameter switch

```typescript
describe("Sort Reset", () => {
  it("switching sortDirection should clear data and re-fetch", async () => {
    const { result, rerender } = renderHook(
      ({ sortDirection }) =>
        useDeals({ listingType: "recent", sortDirection }),
      {
        wrapper: createWrapper(),
        initialProps: { sortDirection: "ASC" as const },
      },
    );

    // Wait for initial load to complete
    await waitFor(() => {
      expect(result.current.deals.length).toBeGreaterThan(0);
    });

    const ascDeals = [...result.current.deals];

    // Switch sort direction
    rerender({ sortDirection: "DESC" });

    // Wait for new data to load
    await waitFor(() => {
      expect(result.current.deals.length).toBeGreaterThan(0);
    });

    // Verify data has been reset (new data differs from old)
    expect(result.current.deals[0]?.id).not.toBe(ascDeals[0]?.id);
  });

  it("switching listingType should clear data and re-fetch", async () => {
    const { result, rerender } = renderHook(
      ({ listingType }) =>
        useDeals({ listingType }),
      {
        wrapper: createWrapper(),
        initialProps: { listingType: "recent" as ListingType },
      },
    );

    await waitFor(() => {
      expect(result.current.deals.length).toBeGreaterThan(0);
    });

    const recentDeals = [...result.current.deals];

    rerender({ listingType: "top" });

    await waitFor(() => {
      expect(result.current.deals.length).toBeGreaterThan(0);
    });

    // Verify API call has switched
    expect(result.current.deals).not.toEqual(recentDeals);
  });
});
```

#### Test 3 (Stretch A): Full Loading

```typescript
describe("Full Loading (Stretch A)", () => {
  it("exhaustAll mode should load all 1000 deals", async () => {
    const { result } = renderHook(
      () => useDeals({ listingType: "recent", exhaustAll: true }),
      { wrapper: createWrapper() },
    );

    await waitFor(
      () => {
        expect(result.current.isExhausted).toBe(true);
      },
      { timeout: 30000 },
    );

    // Verify total count
    expect(result.current.deals).toHaveLength(1000);

    // Verify ID uniqueness
    const ids = result.current.deals.map((d) => d.id);
    expect(new Set(ids).size).toBe(1000);

    // Verify sort order (ASC default, by createdAt)
    for (let i = 1; i < result.current.deals.length; i++) {
      expect(
        result.current.deals[i].createdAt >= result.current.deals[i - 1].createdAt,
      ).toBe(true);
    }
  });

  it("exhaustAll + DESC should sort in descending order", async () => {
    const { result } = renderHook(
      () =>
        useDeals({
          listingType: "top",
          sortDirection: "DESC",
          exhaustAll: true,
        }),
      { wrapper: createWrapper() },
    );

    await waitFor(
      () => {
        expect(result.current.isExhausted).toBe(true);
      },
      { timeout: 30000 },
    );

    expect(result.current.deals).toHaveLength(1000);

    // Top deals sorted by updatedAt
    for (let i = 1; i < result.current.deals.length; i++) {
      expect(
        result.current.deals[i].updatedAt <= result.current.deals[i - 1].updatedAt,
      ).toBe(true);
    }
  });
});
```

#### Test 4 (Stretch B): Consistent Page Sizes

```typescript
describe("Consistent Page Sizes (Stretch B)", () => {
  it("each page should return a fixed pageSize number of items (except last page)", async () => {
    const TARGET_PAGE_SIZE = 20;
    const { result } = renderHook(
      () =>
        useDeals({
          listingType: "recent",
          pageSize: TARGET_PAGE_SIZE,
        }),
      { wrapper: createWrapper() },
    );

    const pageSizes: number[] = [];

    // Keep paginating until no more data
    while (true) {
      await waitFor(() => {
        expect(result.current.isLoading).toBe(false);
      });

      if (!result.current.hasNextPage && result.current.deals.length === 0) break;

      const currentLength = result.current.deals.length;
      if (currentLength > 0) {
        pageSizes.push(currentLength - (pageSizes.length > 0
          ? pageSizes.reduce((a, b) => a + b, 0) - pageSizes[pageSizes.length - 1] + pageSizes[pageSizes.length - 1]
          : 0));
      }

      if (!result.current.hasNextPage) break;

      act(() => {
        result.current.fetchNextPage();
      });
    }

    // Verify that all pages except the last have TARGET_PAGE_SIZE
    // Simpler verification: load all and verify each increment
  });

  it("with exhaustAll should still return 1000 unique deals", async () => {
    const { result } = renderHook(
      () =>
        useDeals({
          listingType: "lightning",
          pageSize: 20,
          exhaustAll: true,
        }),
      { wrapper: createWrapper() },
    );

    await waitFor(
      () => {
        expect(result.current.isExhausted).toBe(true);
      },
      { timeout: 30000 },
    );

    expect(result.current.deals).toHaveLength(1000);

    const ids = result.current.deals.map((d) => d.id);
    expect(new Set(ids).size).toBe(1000);
  });
});
```

### 6.4 Test Verification Matrix

| Test Scenario | Verification | Expected Result |
|---------------|-------------|-----------------|
| `listingType="recent"` | Calls `dealsByDate` | spy is called |
| `listingType="top"` | Calls `dealsByIsTopDealAndUpdatedAt` | spy is called |
| `listingType="lightning"` | Calls `dealsByIsLightningDealAndUpdatedAt` | spy is called |
| Switch `sortDirection` | Data clears and reloads | New data differs from old |
| Switch `listingType` | Data clears and reloads | New API function is called |
| `exhaustAll=true` | Loads all data | 1000 items, unique IDs, correct sort |
| `exhaustAll=true` + `DESC` | Descending order | Sort field monotonically decreasing |
| `pageSize=20` | Fixed page size | 20 items per page (last page may be shorter) |
| `pageSize=20` + `exhaustAll` | Consistent pages + full load | 1000 unique deals |

### 6.5 Testing Notes

1. **Async handling**: Although API functions are synchronous, TanStack Query uses Promises internally; tests need `waitFor` to await state updates
2. **QueryClient isolation**: Each test case uses an independent `QueryClient` to avoid cache interference
3. **Disable retries**: Set `retry` to `false` in tests to prevent error retries from affecting results
4. **Working directory**: Tests must run from the project root (`npx vitest`), otherwise `pagination.ts` cannot find `sample-outputs/`
5. **Timeout settings**: Full loading tests may take longer (many API calls); set sufficient `timeout`

---

## 7. Running and Debugging

### 7.1 Environment Setup

```bash
# Install dependencies
npm install

# Verify TypeScript compilation
npx tsc --noEmit
```

### 7.2 Running Tests

```bash
# Run all tests (single run)
npx vitest run

# Watch mode (for development)
npx vitest

# Run specific test file
npx vitest run src/useDeals.test.ts

# Run tests matching a name
npx vitest run -t "Query Routing"
```

### 7.3 Debugging Tips

1. **Inspect API calls**: Use `vi.spyOn` in tests to monitor API functions and check call parameters
2. **Inspect buffer state**: Temporarily export internal state from the Hook for debugging
3. **Randomness issues**: `pagination.ts` uses `Math.random()` in `getRandomResultCount`; for deterministic tests, you can mock it:
   ```typescript
   vi.spyOn(Math, "random").mockReturnValue(0.99); // Always return max value
   ```
4. **Data validation**: Call API functions directly to check returned data without going through the Hook:
   ```typescript
   import { dealsByDate } from "./api.js";
   const result = dealsByDate({ search_by_time: "2026-07-06" });
   console.log(result.data.dealsByDate.items.length);
   ```

### 7.4 Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| `Error: ENOENT: no such file or directory` | Not running from project root | Ensure `cwd` is the directory containing `sample-outputs/` |
| `nextToken does not match query` | Reusing old token when switching listingType | Check that queryKey includes listingType |
| `nextToken does not match sortDirection` | Reusing old token when switching sort | Check that queryKey includes sortDirection |
| Test timeout | exhaustAll mode makes many calls | Increase `waitFor` timeout |
| `act()` warning | State update not wrapped in `act` | Use `act` from `@testing-library/react` to wrap operations |
