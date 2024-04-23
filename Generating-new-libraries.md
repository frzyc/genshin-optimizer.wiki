For a library named `$lib`, in directory `$dir` (`common`, `gi`, `pando` or `sr` at the moment) run:

`nx g lib $dir-$lib --directory libs/$dir/$lib --importPath @genshin-optimizer/$dir/$lib`

For example, generating the Star Rail UI library named `sr-ui`:

`nx g lib sr-ui --directory libs/sr/ui --importPath @genshin-optimizer/sr/ui`

## tsconfig.base.json
If you generate a React library, and you change the base barrel file from `index.ts` to `index.tsx`, make sure to update `tsconfig.base.json` as well.

## Vitest
If you choose to generate unit tests for your library, and they use Vitest, you will need to add the following to `defineConfig` in `vitest.config.ts`:

```typescript
  resolve: {
    alias: [
      // e.g. Resolves '@genshin-optimizer/pando/engine' -> 'libs/pando/engine/src'
      {
        find: /@genshin-optimizer\/([a-z-]*)\/([a-z-]*)/,
        replacement: resolve('libs/$1/$2/src'),
      },
    ],
  },
```

So the full `vitest.config.ts` will look similar to:
```typescript
import { resolve } from 'path'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals: true,
    cache: {
      dir: '../../../node_modules/.vitest',
    },
    include: ['src/**/*.{test,spec}.{js,mjs,cjs,ts,mts,cts,jsx,tsx}'],
    environment: 'jsdom',
  },
  resolve: {
    alias: [
      // e.g. Resolves '@genshin-optimizer/pando/engine' -> 'libs/pando/engine/src'
      {
        find: /@genshin-optimizer\/([a-z-]*)\/([a-z-]*)/,
        replacement: resolve('libs/$1/$2/src'),
      },
    ],
  },
})
```