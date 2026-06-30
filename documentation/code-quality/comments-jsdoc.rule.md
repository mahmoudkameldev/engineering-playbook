### 1. JSDoc schema for type definitions
All exported TypeScript type definitions (`interface`, `type`, `enum`, `union`, `generic`, etc.) must include a JSDoc comment directly above the declaration using the schema below.

The documentation must clearly describe:

- The purpose and responsibility of the type.
- When and where the type should be used.
- The type category.
- Any internal or external dependencies associated with the type.

```ts
/**
 * Type name.
 * Describe what this type represents and when it should be used.
 *
 * @type
 * Define the type category (interface, type alias, enum, union, generic, etc.).
 *
 * @dependency
 * Document any internal or external dependencies that this type relies on.
 * Include imported types, shared contracts, schemas, or domain models.
 */
```

### 2. JSDoc schema for components
All exported React components must include a JSDoc comment directly above the component declaration using the schema below.

The documentation must clearly describe:

- The purpose and responsibility of the component.
- When and where the component should be used.
- The component category or role within the application.
- Any internal or external dependencies required by the component.
- Any important usage notes or constraints.

```ts
/**
 * Type name.
 * Describe what this type represents and when it should be used.
 *
 * @component
 * Define the component category (ui, feature, skeleton, shared.).
 *
 * @type
 * Define the component type (presentational, container, controlled, uncontrolled, compound, headless, page).
 *
 * @dependency
 * Document any internal or external dependencies used by the component.
 * Include hooks, contexts, services, providers, or third-party libraries.
 */
```

### 3. JSDoc schema for pages
All exported page components must include a JSDoc comment directly above the component declaration using the schema below.

The documentation must clearly describe:
- The purpose and responsibility of the page.
- The route or application area represented by the page.
- The page category.
- Any important dependencies used by the page.
- Any access requirements, guards, or usage constraints.

```ts
/**
 * Page name.
 * Describe the purpose of the page and the user workflow it supports.
 *
 * @page
 * Define the page category (public, protected, auth, dashboard, settings, error, etc.).
 *
 * @route
 * Define the route associated with the page.
 */
```

### 4. JSDoc schema for providers
All exported provider components must include a JSDoc comment directly above the component declaration using the schema below.

The documentation must clearly describe:
- The purpose and responsibility of the provider.
- The state, context, or functionality managed by the provider.
- The provider category.
- Any important dependencies used by the provider.
- Any usage requirements or constraints.

```ts
/**
 * Provider name.
 * Describe the purpose of the provider and the functionality it manages.
 *
 * @provider
 * Define the provider category (context, state, theme, auth, query, localization, etc.).
 *
 * @scope
 * Define the application scope affected by this provider.
 */
```

### 5. JSDoc schema for layouts
All exported layout components must include a JSDoc comment directly above the component declaration using the schema below.

The documentation must clearly describe:
- The purpose and responsibility of the layout.
- The pages or sections that use the layout.
- The layout category.
- Any important dependencies used by the layout.
- Any structural or rendering constraints.

```ts
/**
 * Layout name.
 * Describe the purpose of the layout and the pages it serves.
 *
 * @layout
 * Define the layout category (dashboard, auth, marketing, public, admin, etc.).
 *
 * @usage
 * Define where this layout should be used.
 */
```

### 6. JSDoc schema for utilities
All exported utility functions must include a JSDoc comment directly above the declaration using the schema below.

The documentation must clearly describe:
- The purpose and responsibility of the utility.
- The problem it solves.
- Input and output expectations.
- Any important dependencies or side effects.

```ts
/**
 * Utility name.
 * Describe the purpose of the utility and the problem it solves.
 *
 * @utility
 * Define the utility category (formatter, validator, parser, converter, helper, etc.).
 *
 * @returns
 * Describe the returned value.
 */
```