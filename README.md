# xmip-core-contract-sql

The SQL (Structured Query Language) content contract, a technology of
[xmip-core-contract](https://github.com/xmip-io/xmip-core-contract).

Two claims. **Well-formedness is a given**: the Stream is UTF-8 text that
tokenizes and splits cleanly — balanced quotes, comments and parentheses,
statements separated by `;`, each beginning with a keyword the contract
knows: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `WITH`, `CALL`,
`VALUES` or `SET`, a data definition statement (`CREATE`, `ALTER`, `DROP`,
`TRUNCATE`), a data control one (`GRANT`, `REVOKE`) or a transaction control
one (`BEGIN`, `START`, `COMMIT`, `ROLLBACK`). **Conformance once the
statement kinds allowed are bound**: every script is held to them, and each
statement outside the set is named by its kind and position, `statement N`. The kinds are the keywords
in lower case and the class words `ddl`, `dml` (`INSERT`, `UPDATE`,
`DELETE`, `MERGE`), `read-only` (`SELECT`, `WITH ... SELECT`, `VALUES`),
`tcl` and `dcl`, comma-separated: `select,insert` or `read-only`.

The text is standard SQL (ISO/IEC 9075) statement text, vendor-neutral: nothing
here knows a dialect, and nothing executes.

The text is read through `xmip-core-library-codec`'s character reader: any
Unicode whitespace separates tokens, a word may hold any letter, and a
token's column counts characters. A quoted string or identifier, its
doubled quote undone, is read by `xmip-core-library-sql`'s `Delimiter`, and
a statement's kind is the `Verb` it opens with there, the one SQL in the
estate (ADR-0044, amendment 2026-10-12).

## The declaration

`src/declaration.rs`: `SETTINGS`, `reference`, the statement kinds allowed,
and `NAME`, `sql`, the word a Validate step's `format` names it by ([Adding
a contract](../doc/adding-a-contract.md#the-declaration)).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
