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
} else { //you might not even use this `else` clause if just wanna get the Ok result
    //now res.err is guaranteed by typescript
    console.log(res.err.message); //error message
    doSomething(res.err.code) //do something with the error code
    console.error(JSON.stringify(res.err)) //print out whatever error is received
    //...
}
```
**Reference:** [`libsqlExecute`](https://github.com/DaBigBlob/libsql-stateless/wiki/libsqlExecute), [`libsqlStatementResOkData`](#libsqlStatementResOkData), [`libsqlStreamResErrData`](#libsqlStreamResErrData), [`libsqlPipelineResErr`](#libsqlPipelineResErr)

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
---
<br><br>

## libsqlError
The final wrapper for error in this library for what is returned by server.
### Structure
```ts
{
    kind: "libsqlPipelineResErr"|"libsqlStreamResErrData",
    error_data: libsqlStreamResErrData|{
        server_message: libsqlPipelineResErr
        http_status_code: number,
        http_status_text: string
    }
}
```
**Reference:** [`libsqlStreamResErrData`](#libsqlStreamResErrData), [`libsqlPipelineResErr`](#libsqlPipelineResErr)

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
**Reference:** [`libsqlStreamResOk`](#libsqlStreamResOk), [`libsqlStreamResErr`](#libsqlStreamResErr)

---
<br><br>

## libsqlPipelineResErr
Returned when something went seriously wrong with the server.
### Structure
```ts
string | 
{
    error: string
}
```
---
<br><br>

## libsqlCloseStreamReq
### Structure
```ts
{
    type: "close",
}
```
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
**Reference:** [`libsqlSQLStatement`](#libsqlSQLStatement)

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
**Reference:** [`libsqlBatchReqStep`](#libsqlBatchReqStep)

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
**Reference:** [`libsqlCloseStreamResOk`](#libsqlCloseStreamResOk), [`libsqlExecuteStreamResOk`](#libsqlExecuteStreamResOk), [`libsqlBatchStreamResOk`](#libsqlBatchStreamResOk)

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
**Reference:** [`libsqlStreamResErrData`](#libsqlStreamResErrData)

---
<br><br>

## libsqlSQLStatement
An SQL statement, formatted for the server.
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
**Reference:** [`libsqlSQLValue`](#libsqlSQLValue)

---
<br><br>

## libsqlBatchReqStep
A step in a batch request.
### Structure
```ts
{
    condition?: libsqlBatchReqStepExecCond | null,
    stmt: libsqlSQLStatement,
}
```
**Reference:** [`libsqlBatchReqStepExecCond`](#libsqlBatchReqStepExecCond), [`libsqlSQLStatement`](#libsqlSQLStatement)

A batch step is executed only when `condition` is either `null` or evaluates to `true`.

---
<br><br>

## libsqlCloseStreamResOk
### Structure
```ts
{
    type: "close",
}
```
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
**Reference:** [`libsqlStatementResOkData`](#libsqlStatementResOkData)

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
**Reference:** [`libsqlBatchStreamResOkData`](#libsqlBatchStreamResOkData)

---
<br><br>

## libsqlStreamResErrData
Returned when something went wrong with the server.
### Structure
```ts
{
    message: string,
    code?: string | null
}
```
Errors can be returned by the server in many places in the protocol, and they
are always represented with the `libsqlStreamResErrData` structure. The `message` field contains
an English human-readable description of the error. The `code` contains a
machine-readable error code.

At this moment, the error codes are not yet stabilized and depend on the server
implementation.

---
<br><br>

## libsqlSQLValue
Types of values returned by the server. You are responsible for processing them appropriately. Or you could use [`libsql-stateless-easy`](https://github.com/DaBigBlob/libsql-stateless-easy) instead of this library.
### Structure
```ts
    { type: "null" } |
    { type: "integer", value: string } |
    { type: "float", value: number } |
    { type: "text", value: string } |
    { type: "blob", base64: string };
```
The type of the value depends on the `type` field:

- `null`: the SQL NULL value.
- `integer`: a 64-bit signed integer. In JSON, the `value` is a string to avoid
  losing precision, because some JSON implementations treat all numbers as
  64-bit floats.
- `float`: a 64-bit float.
- `text`: a UTF-8 string.
- `blob`: a binary blob with. In JSON, the value is base64-encoded.
---
<br><br>

## libsqlBatchReqStepExecCond
Each of these evaluates to either `true` or `false`.
### Structure
```ts
    { type: "ok", step: number } | //uint32: 0-based index in the steps array
    { type: "error", step: number } | //uint32: 0-based index in the steps array
    { type: "not", cond: libsqlBatchReqStepExecCond } |
    { type: "and", conds: Array<libsqlBatchReqStepExecCond> } |
    { type: "or", conds: Array<libsqlBatchReqStepExecCond> } |
    { type: "is_autocommit" };
```
**Reference:** [`libsqlBatchReqStepExecCond`](#libsqlBatchReqStepExecCond)

- `ok` evaluates to true if the `step` (referenced by its 0-based index) was
executed successfully. If the statement was skipped, this condition evaluates to
false.
- `error` evaluates to true if the `step` (referenced by its 0-based index) has
produced an error. If the statement was skipped, this condition evaluates to
false.
- `not` evaluates `cond` and returns the logical negative.
- `and` evaluates `conds` and returns the logical conjunction of them.
- `or` evaluates `conds` and returns the logical disjunction of them.
- `is_autocommit` evaluates to true if the stream is currently in the autocommit
  state (not inside an explicit transaction)

---
<br><br>

## libsqlStatementResOkData
The data returned by the server on execution of an SQL statement.
### Structure
```ts
{
    cols: Array<libsqlSQLColumnElm>,
    rows: Array<Array<libsqlSQLValue>>,
    affected_row_count: number, //uint32
    last_insert_rowid: string | null
}
```
**Reference:** [`libsqlSQLColumnElm`](#libsqlSQLColumnElm), [`libsqlSQLValue`](#libsqlSQLValue)

---
<br><br>

## libsqlBatchStreamResOkData
The data returned by the server on execution of a batch of SQL statement.
### Structure
```ts
{
    step_results: Array<libsqlStatementResOkData | null>,
    step_errors: Array<libsqlStreamResErrData | null>
}
```
**Reference:** [`libsqlStatementResOkData`](#libsqlStatementResOkData), [`libsqlStreamResErrData`](#libsqlStreamResErrData)

---
<br><br>

## libsqlSQLColumnElm
An element of the returned column array.
### Structure
```ts
{
    name: string | null,
    decltype: string | null
}
```
---
<br><br>