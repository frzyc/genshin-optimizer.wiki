## Check source-explorer
```
npm install -g source-map-explorer
nx run frontend:build:development
source-map-explorer 'dist/apps/frontend/*.js'
```

## Alternate bundle analyzer
```
nx run frontend:build:development
npx webpack-bundle-analyzer dist\apps\frontend\stats.json
```