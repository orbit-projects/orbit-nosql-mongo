# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Remove the public source layout inventory and shorten development guidance to the checks and
  provider boundaries contributors need.
- Remove workspace-specific sibling checkout instructions from the README.
- Add an asynchronous MongoDB adapter for typed NoSQL repositories and the shared `orbit-data`
  CRUD contract, with bounded lists, sanitized provider errors, and explicit client cleanup.
- Add an optional Core plugin for lazy application-managed client lifecycle. The adapter does not
  promise multi-document transactions; those require supported deployment topology and an explicit
  future session contract.
