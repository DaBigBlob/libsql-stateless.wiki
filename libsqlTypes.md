## libsqlResult
Every function in this library returns a `libsqlResult<T, R>` type.

`libsqlResult<T, R>` is either:
```ts
{
    isOk: true,
    val: T
}
```
or:
```ts
{
    isOk: false,
    err: R
}
```
For example, the function `await`[`libsqlExecute`](https://github.com/DaBigBlob/libsql-stateless/wiki/libsqlExecute) returns `libsqlResult<libsqlStatementResOkData, libsqlStreamResErrData|libsqlPipelineResErr>`, which is either:
```ts
{
    isOk: true,
    val: libsqlStatementResOkData
}
```
or:
```ts
{
    isOk: false,
    err: libsqlStreamResErrData|libsqlPipelineResErr
}
```
### Benefits of Result Type
- No need of ugly try { } catch { }.
- Elegant error handling:
```ts
//you can do something like
const res = await libsqlExecute(conf, {sql: "SELECT * FROM mad_cats;"});

if (res.isOk) {
    //now res.val is guaranteed by typescript [js users, sorry]
    console.log(res.val.rows); //the rows returned
    console.log(res.val.affected_row_count) //affected rows
    //...
} else {
    //now res.err is guaranteed by typescript
    console.log(res.err.message); //error message
    doSomething(res.err.code) //do something with the error code
    //...
}
```
**Reference:** [`libsqlStatementResOkData`](#libsqlStatementResOkData), [`libsqlStreamResErrData`](#libsqlStreamResErrData), [`libsqlPipelineResErr`](#libsqlPipelineResErr)

---
<br><br>

## libsqlConfig
The connection config to your libsql-server (DB)
### Structure
```ts
{
    db_url: string,
    authToken?: string
}
```
**Reference:** [``](#)

---
<br><br>

## libsqlPipelineReq
### Structure
```ts
{
    baton: string | null,
    requests: Array<libsqlCloseStreamReq|libsqlExecuteStreamReq|libsqlBatchStreamReq>
}
```
**Reference:** [`libsqlCloseStreamReq`](#libsqlCloseStreamReq), [`libsqlExecuteStreamReq`](#libsqlExecuteStreamReq), [`libsqlBatchStreamReq`](#libsqlBatchStreamReq)

---
<br><br>

## libsqlPipelineResOk
### Structure
```ts
{
    baton: string | null,
    base_url: string | null,
    results: Array<libsqlStreamResOk|libsqlStreamResErr>
}
```
**Reference:** sss

---
<br><br>

## libsqlPipelineResErr
### Structure
```ts
string | 
{
    error: string
}
```
**Reference:** sss

---
<br><br>

## libsqlCloseStreamReq
### Structure
```ts
{
    type: "close",
}
```
**Reference:** sss

---
<br><br>

## libsqlExecuteStreamReq
### Structure
```ts
{
    type: "execute",
    stmt: libsqlSQLStatement
}
```
**Reference:** sss

---
<br><br>

## libsqlBatchStreamReq
### Structure
```ts
{
    type: "batch",
    batch: {
        steps: Array<libsqlBatchReqStep>,
    }
}
```
**Reference:** sss

---
<br><br>

## libsqlStreamResOk
### Structure
```ts
{
    type: "ok",
    response:  libsqlCloseStreamResOk|libsqlExecuteStreamResOk|libsqlBatchStreamResOk
}
```
**Reference:** sss

---
<br><br>

## libsqlStreamResErr
### Structure
```ts
{
    type: "error",
    error: libsqlStreamResErrData
}
```
**Reference:** sss

---
<br><br>

## libsqlSQLStatement
### Structure
```ts
{
    sql: string,
    args?: Array<libsqlSQLValue>,
    named_args?: Array<{
        name: string,
        value: libsqlSQLValue,
    }>,
    want_rows?: boolean,
}
```
**Reference:** sss

---
<br><br>

## libsqlBatchReqStep
### Structure
```ts
{
    condition?: libsqlBatchReqStepExecCond | null,
    stmt: libsqlSQLStatement,
}
```
**Reference:** sss

---
<br><br>

## libsqlCloseStreamResOk
### Structure
```ts
{
    type: "close",
}
```
**Reference:** sss

---
<br><br>

## libsqlExecuteStreamResOk
### Structure
```ts
{
    type: "execute",
    result: libsqlStatementResOkData
}
```
**Reference:** sss

---
<br><br>

## libsqlBatchStreamResOk
### Structure
```ts
{
    type: "batch",
    result: libsqlBatchStreamResOkData,
}
```
**Reference:** sss

---
<br><br>

## libsqlStreamResErrData
### Structure
```ts
{
    message: string,
    code?: string | null
}
```
**Reference:** sss

---
<br><br>

## libsqlSQLValue
### Structure
```ts
    { type: "null" } |
    { type: "integer", value: string } |
    { type: "float", value: number } |
    { type: "text", value: string } |
    { type: "blob", base64: string };
```
**Reference:** sss

---
<br><br>

## libsqlBatchReqStepExecCond
### Structure
```ts
    { type: "ok", step: number } | //uint32: 0-based index in the steps array
    { type: "error", step: number } | //uint32: 0-based index in the steps array
    { type: "not", cond: libsqlBatchReqStepExecCond } |
    { type: "and", conds: Array<libsqlBatchReqStepExecCond> } |
    { type: "or", conds: Array<libsqlBatchReqStepExecCond> } |
    { type: "is_autocommit" };
```
**Reference:** sss

---
<br><br>

## libsqlStatementResOkData
### Structure
```ts
{
    cols: Array<libsqlSQLColumn>,
    rows: Array<Array<libsqlSQLValue>>,
    affected_row_count: number, //uint32
    last_insert_rowid: string | null
}
```
**Reference:** sss

---
<br><br>

## libsqlBatchStreamResOkData
### Structure
```ts
{
    step_results: Array<libsqlStatementResOkData | null>,
    step_errors: Array<libsqlStreamResErrData | null>
}
```
**Reference:** sss

---
<br><br>

## libsqlSQLColumn
### Structure
```ts
{
    name: string | null,
    decltype: string | null
}
```
**Reference:** sss

---
<br><br>