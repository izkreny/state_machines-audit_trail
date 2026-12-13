> 🤖 Written by AI --- read/modified by izkreny! 🤓

# Fail the save when `:if` raises RecordInvalid or Rollback

Issue: #4. The same leak state-machines/state_machines-audit_trail#55 closed for `:context`, through the `:if` option instead.

## Where it leaks

`TransitionAuditing#audit_write` and `#audit_initial` evaluate `:if` through `audit_loggable?` before calling `backend.log`, so an error it raises never reaches the rescue in `Backend::ActiveRecord#log` that turns `ActiveRecord::RecordInvalid` and `ActiveRecord::Rollback` into `RecordNotAudited`. `save` turns the first into `false` and its joined transaction block swallows the second, so an enclosing transaction commits without the row.

Reproduced at 1edf1fa on both paths, inside `Model.transaction { … }`, for both errors:

- Update: the event returns `false`, the stored state is `started`, and the only row is `[nil, nil, "waiting"]`.
- Create: the record is inserted and committed with no audit row at all, the case the issue left unchecked.

`audit_loggable?` is the only place `:if` is evaluated in `lib/`.

## Approach

Evaluate `:if` inside `Backend#log` rather than before it, so it runs under the same rescue as `:context` and fails the same way: `RecordNotAudited`, an error on the owner's audit association, the original error as `cause`, and `audit_record` nil. `TransitionAuditing` keeps no knowledge of Active Record errors.

`Backend#log` takes an optional block, the condition, and writes nothing when the block returns falsy. `audit_write` and `audit_initial` pass `audit_loggable?` as that block instead of guarding the call with it, so a falsy `:if` still skips the row silently. In `audit_initial` the condition then runs after the initial state is read, and is not evaluated when there is no initial state to log, which changes nothing a caller can see.

## Steps

- ::S1:: Add an `ARModelRaisingIf` test model, mirroring `ARModelRaisingContext`, whose `:if` method raises the error it is given, with its transition table.
- ::S2:: Add the five tests `ARModelRaisingContext` has for `:context`, against `:if`: `RecordInvalid` and `Rollback` on update inside an enclosing transaction, the event raising without one, and `RecordInvalid` and `Rollback` on create inside an enclosing transaction.
- ::S3:: Move the `:if` evaluation into `Backend#log` as described under *Approach*.
- ::S4:: Name `:if` alongside `:context` in the README's *Failed audit writes*, in the `RecordNotAudited#audit_record` comment and in the WHY comment on `Backend::ActiveRecord#log`.

## Verification

- ::V1:: `python3 <skill-dir>/scripts/plan-check.py docs/plans/2026-12-13_GHI-4_if-errors-fail-save.md`
- ::V2:: The five new tests, seen red on the pre-fix `lib/` (S1 and S2 applied, S3 not): `bundle exec ruby -Ilib -Itest test/lib/state_machines/audit_trail/backend/active_record_test.rb -n /raising_if/`
- ::V3:: The same command green after S3.
- ::V4:: `bundle exec rake`: the whole suite, then RuboCop.

CI also runs the suite on `gemfiles/rails_edge.gemfile`, and on JRuby and TruffleRuby, which are not run locally.

## Open questions

None.
