## Hello Abc

Create `server.ts`

```ts
import { abc } from 'https://deno.land/x/abc/index.ts'

abc()
  .get('/hello', async c => {
    return 'Hello, Abc!'
  })
  .start('0.0.0.0:8080')
```

Start server

```sh
deno server.ts --allow-net
```

Browse to http://localhost:8080 and you should see `Hello, Abc!` on the page.
