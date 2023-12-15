报错


`error jsdom@23.0.1: The engine "node" is incompatible with this module. Expected version ">=18". Got "16.19.0"`

**Expected version ">=18". Got "16.19.0**

解决：
`yarn config set ignore-engines true`