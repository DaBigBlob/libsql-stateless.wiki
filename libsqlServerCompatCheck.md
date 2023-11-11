This function checks if the server supports `Hrana HTTP API v3`.


### Definition
```ts
async function libsqlServerCompatCheck(conf: libsqlConfig): Promise<libsqlResult<null, null>>
```

### Arguments
- `conf` of type [`libsqlConfig`](https://github.com/DaBigBlob/libsql-stateless/wiki/libsqlTypes#libsqlConfig)

### Returns
#### Type
```ts
Promise<libsqlResult<null, null>>
```
**Reference:** [`libsqlResult`](https://github.com/DaBigBlob/libsql-stateless/wiki/libsqlTypes#libsqlResult)

### Examples
```ts
import { libsqlServerCompatCheck } from "libsql-stateless"; //for mjs
//or
const { libsqlServerCompatCheck } = require("libsql-stateless"); //for cjs

const res = await libsqlServerCompatCheck(conf.db_url);


if (res.isOk) {
    console.log("Server is OK");
} else {
    console.error("Server is not OK"); //try updating your server
}
```