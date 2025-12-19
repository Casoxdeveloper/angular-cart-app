# Modern Angular Cart App Architecture

This document outlines a modernization path for the shopping cart project so it aligns with current Angular and NgRx best practices.

## High-level principles
- Prefer **feature-first** organization over type-based folders. Keep cart, catalog, and shared assets together by feature to simplify ownership and reduce coupling.
- Use **standalone components** where possible (Angular v17+) to minimize boilerplate and speed up compilation. Feature-level routing can still be grouped in routing files for clarity.
- Treat **NgRx** as a feature-scoped store: each feature exports its own actions, reducer, selectors, and effects, then registers them at the feature module or standalone bootstrap level.
- Centralize **API access** in services that return typed observables and handle concerns like caching and error normalization.
- Share UI building blocks through a **Shared UI library** that avoids business logic.
- Keep **models** colocated with the feature that owns them; only cross-cutting interfaces live in a dedicated `models` folder.

## Recommended folder layout
```
src/
  app/
    shared/                    # Cross-cutting UI and utilities
      ui/                      # Buttons, layout primitives, loaders
      services/                # Cross-feature services (e.g., NotificationService)
      models/                  # Truly shared interfaces (e.g., Money, ApiError)
    features/
      catalog/
        components/            # Feature-only components (product-card, product-list)
        pages/                 # Routed containers (catalog page)
        data-access/           # NgRx slice + data services
          + state/             # actions, reducer, selectors, effects
          catalog.api.ts       # API client for products
        models/                # Catalog-specific models (Product)
      cart/
        components/            # cart-item, cart-summary
        pages/                 # cart page/route
        data-access/
          + state/             # actions, reducer, selectors, effects
          cart.api.ts          # For checkout endpoints
        models/                # CartLineItem, CartTotals
      navbar/
        components/
          navbar.component.ts  # Uses selectors to show totals
        data-access/           # Optional: selectors re-exported from cart
    core/                      # App bootstrap, routing config
      app.config.ts            # ProvideRouter + feature lazy loading
      app.component.*          # Shell + layout
```

## NgRx best practices
- **Actions**: colocate with the feature (`features/catalog/data-access/state/catalog.actions.ts`). Prefer `createActionGroup` with payload schemas for readability.
- **Reducers**: use `createFeature` and `createReducer` with strongly typed state models. Export the generated feature selector to keep selectors consistent.
- **Selectors**: keep them feature-scoped; re-export only what other features need from an `index.ts` barrel inside `state/`.
- **Effects**: colocate per feature; keep side effects small and focused. Handle errors with dedicated actions (e.g., `loadProductsFailure`) and surface user-friendly messages through a shared notification service.
- **Entity state**: for product lists, use `EntityAdapter` to manage collections, ids, and loading flags.
- **Testing**: write reducer unit tests per feature and marble tests for effects that touch services.

## Services and data access
- Prefer **feature-specific data services** (e.g., `CatalogApi`) that return typed observables. Avoid having a single global `product.service` doing multiple jobs.
- Keep **DTO mapping** close to data-access layers; convert to domain models before entering the store.
- For **sharing data** between features, expose selectors instead of imperative `SharingDataService`. Components should subscribe to store selectors or inject signals derived from selectors.

## Component guidelines
- Use **presentation vs. container** separation inside each feature:
  - Components in `pages/` handle routing, dispatch actions, and select data.
  - Components in `components/` stay presentation-only and receive `@Input`/`@Output` or signals.
- Adopt **standalone components** with `imports` arrays instead of NgModules when starting new code; wrap legacy modules gradually.
- Prefer **OnPush change detection** and **`async` pipe** for store selectors.

## Routing and lazy loading
- Define app routes in `core/app.config.ts` using `provideRouter`.
- Lazy-load feature routes (`features/catalog/catalog.routes.ts`, `features/cart/cart.routes.ts`) to keep initial bundles small.

## Migration outline
1. **Create feature folders** under `src/app/features/` (catalog, cart, navbar) and move existing components into `components/` or `pages/` as appropriate.
2. **Split store** by feature: create `data-access/state/` folders for catalog and cart, migrating existing actions/reducers/effects into feature-local files.
3. **Replace SharingDataService** usages with selectors. Add derived selectors (e.g., cart total count, total cost) and expose them to navbar or other features through barrel exports.
4. **Introduce data services**: convert `product.service` into `CatalogApi` (products) and a separate checkout service if needed. Each effect should call these services.
5. **Colocate models** with their owning feature**; keep only cross-cutting models in `shared/models`.
6. **Adopt standalone components** for new/updated components. Wrap existing NgModules with `importProvidersFrom` in `main.ts` if needed during transition.
7. **Add testing**: create unit tests for reducers/selectors/effects in each feature; add component tests for critical flows (add to cart, update quantity, checkout).

## Example state structure
```ts
// features/catalog/data-access/state/catalog.reducer.ts
export interface CatalogState {
  products: EntityState<Product> & { loading: boolean; error?: string };
  filters: ProductFilter;
}
```

```ts
// features/cart/data-access/state/cart.reducer.ts
export interface CartState {
  items: EntityState<CartLineItem> & { updatingIds: string[] };
  summary: { totalItems: number; subtotal: number; tax: number; grandTotal: number };
}
```

## Success criteria
- Clear separation of concerns by feature.
- Store logic is localized, testable, and uses selectors instead of shared services for state sharing.
- Data access is typed, isolated, and testable without components.
- Components are lean, using OnPush and standalone patterns, with inputs/outputs or signals.
- Routing is lazy-loaded and configured in a single place.
```
