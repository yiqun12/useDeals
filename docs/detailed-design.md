# useDeals Hook Detailed Design Document

## 1. System Architecture Overview

### 1.1 Architecture Layers

```mermaid
graph TB
    subgraph consumerLayer [Consumer Layer]
        RC[React Component]
    end

    subgraph hookLayer [Hook Layer]
        UD[useDeals Hook]
        BUF[Internal Buffer]
    end

    subgraph queryLayer [Query Management Layer]
        TQ[TanStack Query useInfiniteQuery]
        QC[QueryClient Cache]
    end

    subgraph apiLayer [API Layer]
        DBD[dealsByDate]
        DBT[dealsByIsTopDealAndUpdatedAt]
        DBL[dealsByIsLightningDealAndUpdatedAt]
    end

    subgraph dataLayer [Data Layer]
        PG[paginateDeals Pagination Engine]
        DS[sample-outputs JSON Dataset]
    end

    RC -->|"options: listingType, sortDirection, pageSize, exhaustAll"| UD
    UD -->|"manages buffer"| BUF
    UD -->|"configures query"| TQ
    TQ <-->|"cache management"| QC
    TQ -->|"calls corresponding API"| DBD
    TQ -->|"calls corresponding API"| DBT
    TQ -->|"calls corresponding API"| DBL
    DBD --> PG
    DBT --> PG
    DBL --> PG
    PG -->|"reads data"| DS
```

### 1.2 Responsibility Boundaries

| Layer | Responsibilities | Not Responsible For |
|-------|-----------------|---------------------|
| **useDeals Hook** | Query routing, parameter assembly, buffer management, consistent page sizes, auto full loading | Data sorting, pagination cursor encoding/decoding |
| **TanStack Query** | Cache management, request state tracking, auto refetch, infinite query pagination | Business logic, buffer management |
| **API Functions** | Assembling request parameters, calling pagination engine, returning typed responses | Sort implementation, data storage |
| **Pagination Engine** | Data sorting, random return count, nextToken encoding/decoding, data validation | Caching, UI state |

### 1.3 Data Flow

```mermaid
sequenceDiagram
    participant C as React Component
    participant H as useDeals Hook
    participant B as Internal Buffer
    participant TQ as TanStack Query
    participant API as API Function
    participant PG as Pagination Engine

    C->>H: Pass options
    H->>TQ: Configure useInfiniteQuery
    TQ->>API: queryFn call
    API->>PG: paginateDeals(queryKey, options)
    PG-->>API: ModelDealConnection {items, nextToken}
    API-->>TQ: Typed response
    TQ-->>H: InfiniteData<pages>
    H->>B: Append items to buffer
    H-->>C: Return {deals, hasNextPage, fetchNextPage, ...}
```

---

## 2. Hook Interface Design

### 2.1 Input Parameter Types

```typescript
type ListingType = "recent" | "top" | "lightning";

interface UseDealsOptions {
  /** Deal listing type, maps to different API query functions */
  listingType: ListingType;

  /** Sort direction, defaults to "ASC" */
  sortDirection?: ModelSortDirection;

  /**
   * Consumer's expected fixed page size.
   * When enabled, the Hook internally buffers variable-length API responses
   * and presents fixed-size pagination to consumers.
   * Default: 20
   */
  pageSize?: number;

  /**
   * Whether to automatically load all data.
   * When enabled, the Hook automatically requests the next page after each
   * successful fetch, until nextToken is null.
   */
  exhaustAll?: boolean;
}
```

### 2.2 Return Value Types

```typescript
interface UseDealsReturn {
  /** Currently loaded and consumable deal list */
  deals: Deal[];

  /** Initial loading (no data yet) */
  isLoading: boolean;

  /** Loading more data (already has some data) */
  isFetchingMore: boolean;

  /** Whether there is more data available to load */
  hasNextPage: boolean;

  /** Manually trigger loading the next page */
  fetchNextPage: () => void;

  /** Whether all data has been fully loaded (meaningful in exhaustAll mode) */
  isExhausted: boolean;

  /** Error information */
  error: Error | null;
}
```

### 2.3 Usage Examples

```tsx
// Basic usage: load recent deals, manual pagination
const { deals, hasNextPage, fetchNextPage, isLoading } = useDeals({
  listingType: "recent",
  sortDirection: "DESC",
});

// Full loading mode: automatically load all 1000 items
const { deals, isExhausted } = useDeals({
  listingType: "top",
  exhaustAll: true,
});

// Consistent page size mode: each fetchNextPage yields 20 items
const { deals, fetchNextPage, hasNextPage } = useDeals({
  listingType: "lightning",
  sortDirection: "DESC",
  pageSize: 20,
});
```

---

## 3. Query Routing Mechanism

### 3.1 ListingType to API Function Mapping

```typescript
const QUERY_CONFIG: Record<ListingType, {
  queryKey: DealQueryKey;
  apiFn: (variables: any) => any;
  fixedVariables: Record<string, string>;
  responseKey: DealQueryKey;
}> = {
  recent: {
    queryKey: "dealsByDate",
    apiFn: dealsByDate,
    fixedVariables: { search_by_time: "2026-07-06" },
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

### 3.2 Query Routing Flow

```mermaid
flowchart LR
    LT[listingType] --> SW{Route Selection}
    SW -->|"recent"| R["dealsByDate<br/>search_by_time: string"]
    SW -->|"top"| T["dealsByIsTopDealAndUpdatedAt<br/>isTopDeal: true"]
    SW -->|"lightning"| L["dealsByIsLightningDealAndUpdatedAt<br/>isLightningDeal: true"]
```

### 3.3 Sort Field Mapping

Each query type uses a different sort field on the server side (determined internally by the pagination engine). The Hook does not need to know the sort field; it only passes `sortDirection`:

| ListingType | DealQueryKey | Server Sort Field |
|-------------|-------------|-------------------|
| `recent` | `dealsByDate` | `createdAt` |
| `top` | `dealsByIsTopDealAndUpdatedAt` | `updatedAt` |
| `lightning` | `dealsByIsLightningDealAndUpdatedAt` | `updatedAt` |

---

## 4. State Management and Reset Logic

### 4.1 TanStack Query queryKey Design

```typescript
const queryKey = ["deals", listingType, sortDirection] as const;
```

When `listingType` or `sortDirection` changes, `queryKey` changes accordingly. TanStack Query automatically marks the old queryKey's cache as stale and initiates a fresh request for the new queryKey. This ensures:
- Old data is automatically discarded (not shown to consumers)
- New requests start from `nextToken = undefined` (i.e., the first page)
- No cross-queryKey/sortDirection reuse of old nextToken that would cause the pagination engine to throw

### 4.2 Internal Buffer Reset

When `queryKey` changes, the Hook's internal buffer (used for consistent page size mode) must also be cleared synchronously. Implementation:

```typescript
const prevKeyRef = useRef(queryKey);

useEffect(() => {
  if (!shallowEqual(prevKeyRef.current, queryKey)) {
    bufferRef.current = [];
    exposedPageCountRef.current = 0;
    prevKeyRef.current = queryKey;
  }
}, [queryKey]);
```

### 4.3 State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle: Initialize
    Idle --> Loading: First request triggered
    Loading --> Loaded: First page data arrives
    Loaded --> FetchingMore: fetchNextPage called
    FetchingMore --> Loaded: New page data arrives
    Loaded --> Exhausted: nextToken === null
    FetchingMore --> Exhausted: nextToken === null

    Loading --> Error: Request failed
    FetchingMore --> Error: Request failed

    Loaded --> Idle: listingType/sortDirection changed
    FetchingMore --> Idle: listingType/sortDirection changed
    Exhausted --> Idle: listingType/sortDirection changed
    Error --> Idle: listingType/sortDirection changed
```

---

## 5. Pagination Strategies

### 5.1 Basic Pagination

Using TanStack Query's `useInfiniteQuery`, core configuration:

```typescript
const infiniteQuery = useInfiniteQuery({
  queryKey: ["deals", listingType, sortDirection],

  queryFn: ({ pageParam }) => {
    const config = QUERY_CONFIG[listingType];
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

  getNextPageParam: (lastPage) => lastPage.nextToken,
});
```

Consumers call `fetchNextPage()` to load the next page; TanStack Query automatically manages `nextToken` passing.

### 5.2 Full Loading Mode (Stretch A)

When `exhaustAll = true`, the Hook automatically triggers the next page request after each successful fetch:

```typescript
useEffect(() => {
  if (exhaustAll && infiniteQuery.hasNextPage && !infiniteQuery.isFetchingNextPage) {
    infiniteQuery.fetchNextPage();
  }
}, [exhaustAll, infiniteQuery.hasNextPage, infiniteQuery.isFetchingNextPage, infiniteQuery.data]);
```

Termination condition: `getNextPageParam` returns `undefined` (i.e., when `nextToken === null`), TanStack Query automatically sets `hasNextPage` to `false`.

**Guarantees:**
- Returns a total of 1,000 deals (fixed size of each dataset)
- All `id`s are unique (guaranteed by pagination engine)
- Sort order is correct (pagination engine sorts before paginating)

### 5.3 Consistent Page Size Mode (Stretch B)

#### 5.3.1 Problem Background

The mock API's `limit` parameter is a maximum, not an exact value. Calling with `limit: 20` may return 1~20 items. Directly exposing this to consumers results in inconsistent page sizes (e.g., `[14, 2, 8, ...]`).

#### 5.3.2 Solution: Internal Buffer

```mermaid
flowchart TB
    subgraph apiSide [API Side]
        API[API returns variable-length data]
    end

    subgraph bufferSide [Buffer]
        BUF["Internal buffer[]"]
    end

    subgraph consumerSide [Consumer Side]
        PAGE["Fixed-size pages<br/>e.g.: 20, 20, 20, ..."]
    end

    API -->|"append: 4, 3, 8 items, ..."| BUF
    BUF -->|"extract: fixed pageSize items"| PAGE
```

#### 5.3.3 Buffer Working Principle

The Hook maintains the following internal state:

```typescript
// All raw data fetched by TanStack Query (flattened)
const allFetchedDeals: Deal[] = infiniteQuery.data?.pages.flatMap(p => p.items) ?? [];

// Number of pages already exposed to the consumer
const [exposedPageCount, setExposedPageCount] = useState(0);

// Consumer-visible deals = first (exposedPageCount * pageSize) items
const deals = allFetchedDeals.slice(0, exposedPageCount * pageSize);
```

#### 5.3.4 fetchNextPage Logic

When the consumer calls `fetchNextPage()`:

1. Calculate the number of deals needed for the next page: `needCount = (exposedPageCount + 1) * pageSize`
2. If `allFetchedDeals.length >= needCount`:
   - Slice directly from the buffer, `exposedPageCount += 1`
3. If `allFetchedDeals.length < needCount` and `hasNextPage`:
   - Continue calling the API for more data until buffer is sufficient
   - Expose to consumer after buffer is adequate
4. If `allFetchedDeals.length < needCount` and `!hasNextPage`:
   - This is the last page; expose even if less than pageSize

```mermaid
flowchart TD
    START[fetchNextPage called] --> CALC["Calculate needCount =<br/> exposedPageCount + 1 x pageSize"]
    CALC --> CHECK{Buffer sufficient?}
    CHECK -->|"allFetched >= needCount"| EXPOSE[exposedPageCount += 1<br/>Slice and expose to consumer]
    CHECK -->|"allFetched < needCount"| HAS{Has next page?}
    HAS -->|Yes| FETCH[Call infiniteQuery.fetchNextPage<br/>to fill buffer with more data]
    FETCH --> CHECK
    HAS -->|No| LAST[Expose last page<br/>count may be less than pageSize]
```

#### 5.3.5 Consistency Guarantees

| Guarantee | Implementation |
|-----------|---------------|
| Fixed page size | Only expose after buffer is sufficient; slice length is fixed at `pageSize` |
| Last page may be shorter | When API has no more data, allow a final page with fewer than `pageSize` items |
| No duplicates | TanStack Query's pages array appends in order; pagination engine guarantees no duplicates |
| No skips | Slice sequentially from buffer; no deals are skipped |
| Correct order | Pagination engine sorts before paginating; Hook flattens in page order |

---

## 6. Error Handling

### 6.1 API Layer Exceptions

The pagination engine throws exceptions in the following cases:

| Exception Condition | Error Message | Hook Prevention |
|--------------------|---------------|-----------------|
| `nextToken`'s queryKey doesn't match current query | `"nextToken does not match query"` | Auto-reset via queryKey change when switching listingType |
| `nextToken`'s sortDirection doesn't match current | `"nextToken does not match sortDirection"` | Auto-reset via queryKey change when switching sortDirection |
| `limit <= 0` | `"limit must be greater than 0"` | pageSize defaults to 20; type constraints prevent invalid values |
| `nextToken`'s offset is out of range | `"nextToken offset is out of range"` | Normal flow will not trigger this |

### 6.2 TanStack Query Error Handling

TanStack Query has built-in retry mechanism (3 retries by default). The Hook passes exceptions to consumers via the `error` field in the return value:

```typescript
const error = infiniteQuery.error ?? null;
```

### 6.3 Parameter Change Race Conditions

When users rapidly switch `listingType` or `sortDirection`, TanStack Query automatically cancels in-flight old requests (via AbortSignal) and initiates requests for the new queryKey, preventing race conditions.

---

## 7. Edge Cases

### 7.1 Empty Result Set

Although each dataset currently contains 1,000 items, the Hook design should handle empty datasets:
- First request returns `items: []` + `nextToken: null`
- `deals` returns an empty array, `hasNextPage` is `false`, `isExhausted` is `true`

### 7.2 Last Page Shorter Than pageSize

In consistent page size mode:
- 1,000 items with pageSize=20 yields exactly 50 pages, 20 items each
- If pageSize doesn't evenly divide the total (e.g., pageSize=30), the last page has only `1000 % 30 = 10` items
- The Hook exposes remaining data as the last page when API has no more data

### 7.3 Rapid Consecutive Parameter Switching

- TanStack Query's queryKey mechanism naturally handles this scenario
- Each queryKey change stops the old query and starts a new one
- Buffer is cleared synchronously; consumer sees deals become empty array or new data immediately

### 7.4 Performance in exhaustAll Mode

- With 1,000 items and random API return amounts (1~20), approximately 95 API calls are needed on average
- All calls are synchronous (mock API reads local files), so there's no network latency
- In real scenarios, request rate limiting and memory usage should be considered

---

## 8. Type System Design

### 8.1 Complete Type Definitions

```typescript
import type { Deal, ModelSortDirection, ModelDealConnection, DealQueryKey } from "./types";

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

export interface QueryConfig {
  queryKey: DealQueryKey;
  apiFn: (variables: any) => { data: Record<string, ModelDealConnection> };
  fixedVariables: Record<string, string>;
  responseKey: DealQueryKey;
}
```

### 8.2 Type Dependency Graph

```mermaid
graph LR
    UD[useDeals.ts] -->|imports| T[types.ts]
    UD -->|imports| A[api.ts]
    A -->|imports| T
    A -->|imports| P[pagination.ts]
    P -->|imports| T

    UD -.->|exports| LT[ListingType]
    UD -.->|exports| UDO[UseDealsOptions]
    UD -.->|exports| UDR[UseDealsReturn]
```

---

## 9. File Size Constraints (300 Line Limit)

### 9.1 Constraint Rules

| Rule | Description |
|------|-------------|
| Single file limit | 300 lines (excluding blank lines and pure comment lines) |
| Exempt files | CSS/style files, test files (`*.test.ts`) |
| Scope | All `.ts` / `.tsx` business code files under `src/` |

### 9.2 Line Count Estimates Per File

| File | Responsibility | Estimated Lines | Compliant |
|------|---------------|-----------------|-----------|
| `src/useDeals.ts` | Hook body: type defs + query routing + useInfiniteQuery + buffer + exhaustAll | ~180 lines | ✅ |
| `src/types.ts` | Provided, read-only | 124 lines | ✅ |
| `src/api.ts` | Provided, read-only | 55 lines | ✅ |
| `src/pagination.ts` | Provided, read-only | 174 lines | ✅ |
| `src/useDeals.test.ts` | Test file | ~300+ lines | Exempt |

Since `useDeals.ts` is estimated at ~180 lines, well below the 300-line limit, **no file splitting is needed**. Query route configuration (`QUERY_CONFIG`), type definitions, and the Hook body can all reside in the same file, matching the README's expected structure.

### 9.3 Splitting Strategy If Hook Exceeds 300 Lines

If future feature expansion causes the limit to be exceeded, split as follows:

```
src/
├── useDeals.ts          # Hook body (~120 lines)
├── useDeals.config.ts   # QUERY_CONFIG + type exports (~60 lines)
└── useDeals.test.ts     # Tests (exempt)
```

Splitting principle: **Pagination normalization and buffering logic must remain in `useDeals.ts`** (README requirement: "All pagination normalization and buffering logic belongs in `useDeals`").

---

## 10. Database Design (Third Normal Form)

> Note: The README requirements document focuses on frontend Hook implementation and does not involve backend databases. This section is supplementary design describing the `Deal` entity's 3NF storage scheme in a relational database, for backend reference.

### 10.1 Raw Data Structure Analysis

The `Deal` interface in `types.ts` is a flat wide-table structure with the following 3NF violations:

| Violation Type | Specific Fields | Description |
|---------------|-----------------|-------------|
| **Transitive dependency** | `poster_name`, `poster_img_url` → `poster_id` | Poster info depends on `poster_id`, not directly on PK `id` |
| **Redundant derived** | `title_lowercase` ← `title` | Lowercase version can be computed by app layer or DB generated column |
| **Redundant derived** | `description_lowercase` ← `description` | Same as above |
| **Redundant derived** | `forum_type_lowercase` ← `forum_type` | Same as above |
| **Redundant derived** | `sub_category_lowercase` ← `sub_category` | Same as above |
| **Redundant derived** | `dealer_type_lowercase` ← `dealer_type` | Same as above |
| **Multi-valued attribute** | `available_states[]` | One-to-many relationship should be split into a separate table |
| **Multi-valued attribute** | `available_store_addresses[]`, `available_store_zipcodes[]`, `available_store_geohashes[]` | Store location multi-valued attributes |
| **Multi-valued attribute** | `uploaded_img_links[]` | Image link list |
| **Multi-valued attribute** | `additionalTitles[]`, `additionalLinks[]` | Additional info lists |

### 10.2 3NF Table Structure Design

#### Table 1: `deals` (Main Table)

```sql
CREATE TABLE deals (
    id              VARCHAR(36) PRIMARY KEY,
    short_code      VARCHAR(50) NOT NULL,
    store_sku       VARCHAR(100),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    price           DECIMAL(10,2) NOT NULL,
    prev_price      DECIMAL(10,2),
    price_drop      DECIMAL(10,2),
    deal_link       VARCHAR(2048),
    affiliate_link  VARCHAR(2048),
    img_link        VARCHAR(2048),
    deal_type       VARCHAR(50),
    deal_day_type   VARCHAR(50),
    is_top_deal     BOOLEAN DEFAULT FALSE,
    is_trending_deal BOOLEAN DEFAULT FALSE,
    is_lightning_deal BOOLEAN DEFAULT FALSE,
    instore         BOOLEAN DEFAULT FALSE,
    specific_states BOOLEAN DEFAULT FALSE,
    specific_stores BOOLEAN DEFAULT FALSE,
    free_shipping   BOOLEAN DEFAULT FALSE,
    free_pickup     BOOLEAN DEFAULT FALSE,
    vote            INT DEFAULT 0,
    down_vote       INT DEFAULT 0,
    highest_votes   INT DEFAULT 0,
    highest_ratio   DECIMAL(5,4) DEFAULT 0,
    expired         BOOLEAN DEFAULT FALSE,
    expired_status  VARCHAR(50),
    expired_ttl     INT,
    expired_voted_number            INT DEFAULT 0,
    expired_voted_number_accumulated INT DEFAULT 0,
    reported_number                 INT DEFAULT 0,
    reported_number_accumulated     INT DEFAULT 0,
    expiration_date TIMESTAMP,
    posted_date     TIMESTAMP,
    search_by_time  VARCHAR(50),
    search_by_vote  VARCHAR(50),
    owner           VARCHAR(100),
    poster_id       VARCHAR(36) NOT NULL,
    forum_type      VARCHAR(100),
    sub_category    VARCHAR(100),
    dealer_type     VARCHAR(100),
    _version        INT DEFAULT 1,
    _deleted        BOOLEAN DEFAULT FALSE,
    _last_changed_at BIGINT,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (poster_id) REFERENCES posters(id)
);
```

#### Table 2: `posters` (Posters Table)

Eliminates the transitive dependency of `poster_name`, `poster_img_url` on `poster_id`:

```sql
CREATE TABLE posters (
    id          VARCHAR(36) PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    img_url     VARCHAR(2048)
);
```

#### Table 3: `deal_promotions` (Promotions Table)

Unifies `promotional_code`, `coupon`, `amazon_subscribe_save` into promotion entries:

```sql
CREATE TABLE deal_promotions (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    deal_id     VARCHAR(36) NOT NULL,
    promo_type  ENUM('promotional_code', 'coupon', 'amazon_subscribe_save') NOT NULL,
    code        VARCHAR(200),

    FOREIGN KEY (deal_id) REFERENCES deals(id) ON DELETE CASCADE,
    UNIQUE (deal_id, promo_type)
);
```

#### Table 4: `deal_available_states` (Available States Table)

Decomposes the `available_states[]` multi-valued attribute:

```sql
CREATE TABLE deal_available_states (
    deal_id     VARCHAR(36) NOT NULL,
    state       VARCHAR(50) NOT NULL,

    PRIMARY KEY (deal_id, state),
    FOREIGN KEY (deal_id) REFERENCES deals(id) ON DELETE CASCADE
);
```

#### Table 5: `deal_store_locations` (Store Locations Table)

Decomposes store-related multi-valued attributes, each row represents one store location:

```sql
CREATE TABLE deal_store_locations (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    deal_id     VARCHAR(36) NOT NULL,
    address     VARCHAR(500),
    zipcode     VARCHAR(20),
    geohash     VARCHAR(20),
    place_id    VARCHAR(100),

    FOREIGN KEY (deal_id) REFERENCES deals(id) ON DELETE CASCADE
);
```

#### Table 6: `deal_images` (Images Table)

Decomposes the `uploaded_img_links[]` multi-valued attribute:

```sql
CREATE TABLE deal_images (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    deal_id     VARCHAR(36) NOT NULL,
    img_url     VARCHAR(2048) NOT NULL,
    sort_order  INT DEFAULT 0,

    FOREIGN KEY (deal_id) REFERENCES deals(id) ON DELETE CASCADE
);
```

#### Table 7: `deal_additional_info` (Additional Info Table)

Decomposes `additionalTitles[]` and `additionalLinks[]`:

```sql
CREATE TABLE deal_additional_info (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    deal_id     VARCHAR(36) NOT NULL,
    info_type   ENUM('title', 'link') NOT NULL,
    value       VARCHAR(2048) NOT NULL,
    sort_order  INT DEFAULT 0,

    FOREIGN KEY (deal_id) REFERENCES deals(id) ON DELETE CASCADE
);
```

### 10.3 ER Relationship Diagram

```mermaid
erDiagram
    posters ||--o{ deals : "publishes"
    deals ||--o{ deal_promotions : "has promotions"
    deals ||--o{ deal_available_states : "available in states"
    deals ||--o{ deal_store_locations : "store locations"
    deals ||--o{ deal_images : "product images"
    deals ||--o{ deal_additional_info : "additional info"

    posters {
        VARCHAR id PK
        VARCHAR name
        VARCHAR img_url
    }

    deals {
        VARCHAR id PK
        VARCHAR title
        DECIMAL price
        DECIMAL prev_price
        BOOLEAN is_top_deal
        BOOLEAN is_lightning_deal
        VARCHAR poster_id FK
        VARCHAR forum_type
        VARCHAR sub_category
        VARCHAR dealer_type
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    deal_promotions {
        BIGINT id PK
        VARCHAR deal_id FK
        ENUM promo_type
        VARCHAR code
    }

    deal_available_states {
        VARCHAR deal_id PK_FK
        VARCHAR state PK
    }

    deal_store_locations {
        BIGINT id PK
        VARCHAR deal_id FK
        VARCHAR address
        VARCHAR zipcode
        VARCHAR geohash
    }

    deal_images {
        BIGINT id PK
        VARCHAR deal_id FK
        VARCHAR img_url
        INT sort_order
    }

    deal_additional_info {
        BIGINT id PK
        VARCHAR deal_id FK
        ENUM info_type
        VARCHAR value
    }
```

### 10.4 Allowed Redundancies and Rationale

| Redundant Field | Location | Rationale |
|----------------|----------|-----------|
| `forum_type` | Stored directly in `deals` table, not in a separate table | Limited and stable category values; a separate table would add JOIN overhead; CHECK constraints ensure consistency |
| `sub_category` | Stored directly in `deals` table | Same as above |
| `dealer_type` | Stored directly in `deals` table | Same as above |
| `*_lowercase` fields | **Removed** | Replaced with database generated columns `GENERATED ALWAYS AS (LOWER(column))` or app-layer processing |

### 10.5 3NF Verification

| Normal Form | Verification | Result |
|-------------|-------------|--------|
| **1NF** | All attributes are atomic values; multi-valued attributes decomposed into separate tables | ✅ |
| **2NF** | All non-key attributes fully depend on the primary key (no partial dependencies) | ✅ |
| **3NF** | Transitive dependencies eliminated: `poster_name`/`poster_img_url` moved to `posters` table; promotion info moved to `deal_promotions` | ✅ |
