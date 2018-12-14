## Hello Abc

Create `server.ts`
```ts
import { Abc } from 'https://deno.land/x/net/abc/index.ts'

new Abc()
  .get('/hello', c => {
    return 'Hello, Abc!'
  })
  .start('0.0.0.0:8080')
```
Start server
```sh
deno server.ts --allow-net
```
Browse to http://localhost:8080 and you should see `Hello, Abc!` on the page.
