# Salesforce Apex Bindings for go-tree-sitter

go-tree-sitter bindings for Apex using grammar from
https://github.com/aheber/tree-sitter-sfapex

## Fork changes

This is a fork of [octoberswimmer/go-tree-sitter-sfapex](https://github.com/octoberswimmer/go-tree-sitter-sfapex).

`apex/parser.c` has been updated from aheber/tree-sitter-sfapex **v0.0.10**
(commit `8f408f2`, Nov 2023) to **v0.0.12** (commit `857077f`, Jan 30, 2024).

### What this fixes

The original `parser.c` predated DML security-mode syntax introduced in
Salesforce Summer '23. Statements like:

```apex
insert as user myUsers;
update as system accounts;
delete as user accounts;
upsert as user accounts;
```

were incorrectly flagged as parse errors. v0.0.12 adds the `dml_security_mode`
node (`as user` / `as system`) to all DML statement variants.

### Compatibility

The updated `parser.c` remains at **ABI 13**, which is compatible with the
[smacker/go-tree-sitter](https://github.com/smacker/go-tree-sitter) bindings
used by this module.
