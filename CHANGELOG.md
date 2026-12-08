## [1.3.5] - 2026-12-08

### Fixes:

- 1.3.4 was broken if you imported the styles, due to a change in vite.

## [1.3.4] - 2026-12-08

### Fixes:

- Routing to the same route with a different state value now correctly triggers onUpdated in the component receiving it as a model.

## [1.3.3] - 2026-09-07

### Fixes:

- When calling defineResolves with a resolve name that does not exist in your route, a ref(undefined) is returned isntead of null.

## [1.3.2] - 2026-05-23

### Fixes:

- Fix so that defineResolves returns correct values when routing to a same route with different params.

## [1.3.1] - 2026-04-29

### Features:

- The history state is now passed to the resolve functions via $transition$.

### Fixes:

- The history state was not correctly passed to components via defineModel.

## [1.3.0] - 2026-04-22

### Features:

- In case of a failure when fetching a resolve, the beforeEnterEnd hook will receive the original error (for instance, an axios error due to a 401/Unauthorized http status code).

## [1.2.0] - 2025-09-19

### Features:

- There was no way to navigate to the same route with only a (history) state change and let the route components know about the state change. Although it's still not possible to navigate to a same route, the components can now be notified through a new historyState model value.
- Addition of a v-route-to directive so that any element can trigger a route change when clicked.

## [1.1.0] - 2025-09-16

### Features:

- defineResolves added to let a component easily access the route resolves.

## [1.0.0] - 2024-01-16

This is the initial release of vue3-router-ex.
