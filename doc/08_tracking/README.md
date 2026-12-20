# Tracking — `simple-restaurant`

Use this repository's SDN files as the record of product work. Run the Simple tracking commands from this checkout.

- Bugs use the [SDN database](bug/bug_db.sdn).
- Todos use [the todo database](todo/todo_db.sdn).
- Feature requests use [the feature database](feature/feature_db.sdn).

Use [GitHub Issues](https://github.com/ormastes/simple-restaurant/issues) for external reports and link them from the local records.

## Provenance from `ormastes/simple`

- **Donor path:** `examples/06_io/restaurant_webapp/` on branch `release/1.0.0` (`3b2f68390a7fe343dfd8b7dcce7f36a4a206ac4a`)
- **Handoff ledger:** `doc/03_plan/infra/ecosystem_presentation/repo_split_cohort1_handoff_2026-12-16.sdn` in `ormastes/simple`
- **Historical tracking audit:** At handoff time, `ormastes/simple` held **0** open or closed records in `bug/db/*.sdn`, `todo_db.sdn`, `feature_db.sdn`, `task_db.sdn`, or `plan12` owned by `simple-restaurant`. Five historical compiler/runtime/test-runner bug docs (`sffi_call_authority_2026-08-21.tsv`, `sffi_contract_inventory_2026-08-21.tsv`, `never_compiled_code_sweep_2026-08-18.md`, `sj_segv_struct_param_field_extract_2026-08-27.md`, `test_runner_phantom_failed_after_all_examples_pass_2026-07-20.md`) remain in `ormastes/simple` because their root causes are compiler/runtime/tooling issues.
- **Known Phase 2 work items in `simple-restaurant`:**
  1. Update `models/*.spl` (`Column`/`ColumnType`/`Repository.find_where`/`Validator` rules) to the `release/1.0.0` `std.database.sql` (`TableSchema`/`ColumnDef`/`sql_eq`) and `std.web_framework` APIs.
  2. Relocate/update `test/02_integration/app/restaurant_webapp_spec.spl` and qualify full native/runtime execution once external-checkout `native-build` SCV admission and Stage-4 CLI land on `linux-aarch64`.
