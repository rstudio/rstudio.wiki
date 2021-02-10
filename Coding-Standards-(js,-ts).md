## JavaScript / TypeScript

### General
- indent with 2 spaces
- no line break before opening braces (types, functions, lambdas, etc)
- don't omit optional semicolons at end of statements
- source file names must be all lowercase and may include dashes
- maximum line width of 120

Sample `.prettierrc`:
```
{
  "tabWidth": 2,
  "printWidth": 120,
  "trailingComma": "all",
  "singleQuote": true,
  "semi": true
}
```

### Naming
- Use PascalCase for `type` names
- Use PascalCase for `enum` values
- Use camelCase for `function` and `method` names
- Use camelCase for `property` names and `local variables`
