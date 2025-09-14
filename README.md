# TypeScript
Basic installing compiling and configuration 

Install TypeScript (Globally)
<br> Run:

```
npm install -g typescript
```
Check the version
```
tsc --version
```
Alternative: Local Install (Project-Only)
<br> If you're working in a project and don’t want to install globally:
```
npm install --save-dev typescript
```
Usage:
```
npx tsc
```

Configuration 
```
// remove comment tag in "outDir" for generate output JS
// FROM: // "outDir": "./dist",
// TO: "outDir": "./dist", 
{
  // Visit https://aka.ms/tsconfig to read more about this file
  "compilerOptions": {
    // File Layout
    // "rootDir": "./src",
    "outDir": "./dist",  
    ...
  }
}

```
