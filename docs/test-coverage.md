# snakeprune test coverage: what we check and why you can trust it

This document is written to be read, not skimmed. Its purpose is to let you (or
a colleague who is rightly suspicious of a tool that deletes files) understand
exactly what the test suite guarantees and where its edges are. It is honest
about what is *not* yet covered, because a coverage report that claims
perfection is less trustworthy than one that names its gaps.

As of this writing the suite is **369 tests**, split across six files:

- `tests/test_patterns.py` (113) — does snakeprune correctly understand what a
  Snakemake workflow actually produces?
- `tests/test_walker.py` (25) — does it find the right files on disk?
- `tests/test_delete.py` (23) — does the deletion primitive refuse the things
  it should and only remove the things it should?
- `tests/test_cli.py` (185) — does the whole command-line tool, end to end,
  behave safely under every flag combination that matters?
- `tests/test_ignorefile.py` (11 functions, 14 cases) — is `.snakepruneignore`
  parsed exactly, are entries it cannot interpret refused, and is an ignore
  file above the results directory found?
- `tests/test_report.py` (9) — does the on-disk orphan list return exactly
  what was written, and do the summary and wildcard report count correctly?

Run them all with `python -m pytest` from the project root, in an environment
where `python` on `$PATH` can import `snakemake` (with the project venv:
`PATH=.venv/bin:$PATH python -m pytest`); the extractor uses that `python`, so
with the wrong one first on `$PATH` most tests fail with exit 4. They use a real
Snakemake (the extractor runs as a subprocess), synthetic pipelines, and real
temporary directories — there is almost no mocking, so a passing test means the
real code path ran on a real filesystem.

## The one question that matters

A tool that deletes files earns trust by answering a single question
convincingly:

> **Can it ever delete a file that is actually a live pipeline output, and when
> it does delete, does it remove *only* the files it told you it would?**

Everything below is organised around that question. snakeprune defends the
answer in two parts: first by being *correct* about what counts as an orphan,
and second by layering *refusals* in front of every destructive action so that
a wrong answer cannot quietly turn into data loss.

## Part 1 — Being correct about what is an orphan

An "orphan" is a file under your results directory that no rule in your
workflow could have produced. snakeprune does not guess this from filenames; it
loads your actual Snakemake workflow and asks it what its rules output.

**It reads the real workflow, not a parody of it.** `tests/test_patterns.py`
runs a standalone extractor script as a subprocess against synthetic Snakefiles
and checks that the path patterns it recovers match what Snakemake itself
would resolve. This includes the cases that are easy to get wrong:

- Wildcard constraints, whether declared globally
  (`wildcard_constraints:`), inline (`{x,[0-9]+}`), or rule-local — and the
  precedence between them (rule-local wins). A constraint like `\d+` means
  `results/123.txt` is recognised as live but `results/abc.txt` is not, so the
  constraint genuinely narrows what is considered "produced".
- `multiext(...)` outputs, which expand to several patterns from one
  declaration.
- Rules imported from other files via `module ... use rule * from ...`,
  including the `prefix:` modifier that rewrites their output paths. Without
  this, every file under a prefixed subdirectory would look like an orphan —
  exactly the kind of mass false-positive that would be catastrophic under
  `--delete`. There is a dedicated test for it.
- Repeated wildcards (`results/{s}/{s}.bam`) preserve Snakemake's
  implicit-equality rule via a regex backreference, so `results/a/a.bam`
  matches but `results/a/b.bam` does not.

**It translates those patterns into matchers faithfully.** The conversion from
a Snakemake rule path pattern to an anchored regex escapes literal regex
metacharacters (dots, plus signs, brackets) so they are matched literally, and
the combiner that merges every rule's pattern into one matcher is tested to
preserve the match semantics of the individual patterns — including when
different rules reuse the same wildcard name, which a naive merge would crash
on.

**It fails loudly instead of guessing.** If the workflow environment is wrong,
snakeprune refuses rather than producing a bogus orphan list. The tests cover:
the Snakefile being missing (clean exit, not a crash), Python not being on the
PATH, Snakemake not being importable in that interpreter, and the extractor
emitting unparseable output. Each produces a specific, actionable error message
and a distinct exit code rather than a silent empty pattern set.

**It walks the filesystem deterministically.** `tests/test_walker.py` checks
that the directory walk returns regular files only (never directories), honours
`--ignore` glob patterns, and — importantly for safety — **skips symlinks by
default**. A symlink is only ever visited if you explicitly pass
`--follow-symlinks`. Symlinked subdirectories are never descended into, and the
walker counts and surfaces how many it skipped so a silently-unscanned subtree
cannot hide from you. The `--exclude-dir` option prunes whole subtrees from the
scan, and that pruning is tested for relative paths, absolute paths,
the reported tally, and the refusals (exit 3) for values that do not exist,
are files, are symlinks, lie outside the results directory, or are the results
directory itself (`test_cli_exclude_dir_*`). `--ignore` glob semantics are
parametrised (`test_ignore_glob_semantics`): `*` crosses `/`, and `**/` also
matches zero directories, so `**/*.bai` covers top-level files. Symlinked
directories are counted and reported with and without `--follow-symlinks`
(`test_iter_results_files_counts_skipped_symlinked_dirs_when_following`,
`test_cli_follow_symlinks_reports_skipped_symlinked_dirs`).

### Rule-path normalisation, nested results directories and extractor stdout

Round 2 of review fixes closed several more silent-false-orphan paths:

- Rule paths with `./`, `//`, a trailing `/` or `seg/..` are normalised
  (`test_normalise_rule_path`, `test_cli_scan_unnormalised_rule_paths_are_live`);
  a leading `..` resolves against the workdir, and a `..` after a wildcard
  segment is refused with exit 4
  (`test_find_rule_patterns_refuses_dotdot_after_wildcard`,
  `test_cli_scan_dotdot_after_wildcard_exits_4`).
- Scanned files are matched by the results directory's path relative to the
  workflow workdir, including via a symlinked results dir, a results dir equal
  to the workdir, and the basename fallback (`test_results_match_prefix`,
  `test_cli_scan_nested_results_dir_uses_workdir_relative_path`,
  `test_cli_scan_results_dir_via_symlink_matches`,
  `test_cli_scan_results_dir_equal_to_workdir`,
  `test_cli_basename_guard_uses_match_prefix`).
- Constraints with numeric backreferences stay correct when rule patterns are
  combined (`test_combine_rule_patterns_*backrefs*`,
  `test_cli_scan_constraint_with_numeric_backref`).
- A Snakefile that prints, including from a child process, no longer corrupts
  the extractor's JSON (`test_run_extractor_tolerates_print_in_snakefile`,
  `test_run_extractor_tolerates_child_process_stdout`,
  `test_cli_scan_with_print_in_snakefile`).
- A literal prefix is no longer cut at an escaped `\(`, and rule prefixes are
  computed once per scan (`test_extract_literal_prefix_*escaped_paren*`,
  `test_attribute_orphan_uses_precomputed_prefixes`).

### Final-review fixes

- Scanning the workflow directory itself is refused (exit 3), a dry run
  included, unless `--allow-basename-mismatch` is passed
  (`test_cli_delete_refused_when_results_dir_is_workdir`,
  `test_cli_dry_run_refuses_scanning_the_workdir`,
  `test_cli_delete_workdir_allowed_with_override`).
- A file is live if it matches under the workdir-relative prefix *or* the
  results-dir basename, so running `snakemake` from a directory snakeprune does
  not know about does not orphan relative outputs
  (`test_cli_scan_workdir_directive_with_absolute_rule_keeps_relative_outputs`).
- An orphan that matches a rule only if an unconstrained wildcard spans `/` is
  reported on stderr (never stdout) and held back from `--delete` and `--trash` unless
  `--delete-ambiguous` is passed; an explicitly constrained wildcard is never
  ambiguous (`test_cli_scan_ambiguous_orphan_is_listed_but_not_deleted`,
  `test_cli_scan_only_ambiguous_orphans_deletes_nothing`,
  `test_cli_scan_delete_ambiguous_flag_deletes_them`,
  `test_cli_scan_ambiguous_orphan_is_held_back_from_trash`,
  `test_cli_scan_constrained_wildcard_orphan_is_not_ambiguous`).
- The scan (dry run included) is refused while `.snakemake/locks` in the
  working directory is non-empty, unless `--allow-locked`; an empty locks
  directory does not block
  (`test_cli_scan_delete_refuses_while_snakemake_locks_exist`,
  `test_cli_dry_run_refuses_while_snakemake_locks_exist`,
  `test_cli_scan_empty_locks_directory_does_not_block`,
  `test_cli_scan_locks_are_checked_in_the_directory_option_workdir`).
- The filesystem root is refused, dry run included
  (`test_cli_scan_delete_refuses_filesystem_root`,
  `test_cli_dry_run_refuses_filesystem_root`).
- A `workdir:` directive is honoured as Snakemake honours it, and
  `--directory` overrides it; nested results directories and leading `..`
  paths resolve against it (`test_cli_scan_honours_workdir_directive_for_nested_results`,
  `test_cli_scan_workdir_directive_resolves_leading_dotdot`,
  `test_cli_scan_directory_option_sets_workdir`; see also *Fable review
  fixes* below).
- Names stored decomposed on disk match composed rule text and `--ignore` globs
  (`test_cli_scan_matches_decomposed_unicode_names_on_disk`,
  `test_cli_scan_ignore_glob_matches_decomposed_unicode_names`), including
  when the results directory's own name is the decomposed one
  (`test_cli_scan_results_dir_with_decomposed_name_relative_rule`,
  `test_cli_scan_results_dir_with_decomposed_name_absolute_rule`).
- `--ignore "dir/**"` reads `dir` both as a glob and as literal text, so
  `run[1]/**` protects a directory named `run[1]`
  (`test_cli_scan_ignore_subdir_glob_treats_prefix_literally_too`).
- `--ignore` globs compile to one regex; repeated `**/` collapse and more than
  three separate `**/` are refused
  (`test_ignore_glob_repeated_double_stars_collapse`,
  `test_ignore_glob_with_too_many_double_stars_is_rejected`,
  `test_cli_scan_ignore_glob_with_too_many_double_stars_refuses`).
- `--exclude-dir` must match the on-disk spelling, so `KEEP` for `keep/` is
  refused instead of silently protecting nothing
  (`test_cli_exclude_dir_wrong_case_refuses`).
- `--exclude-dir` reached through a symlinked parent directory is refused, since
  the walk reaches those files by their real path
  (`test_cli_exclude_dir_through_symlinked_parent_refuses`).
- A results directory spelled `.`, `..` or `x/..` is treated by its real name:
  trash targets stay inside the trash directory and the naughty-directory guard
  still fires (`test_cli_scan_trash_stays_inside_trash_when_results_dir_ends_in_dotdot`,
  `test_cli_scan_naughty_dir_spelled_as_dot_still_refuses`).
- `--trash` inside the results tree is detected by file identity, so another
  letter case on a case-insensitive filesystem is refused
  (`test_cli_scan_trash_inside_results_via_other_letter_case_refuses`; skipped
  on case-sensitive filesystems).
- A `--trash` path that is itself a file, and a dangling-symlink ancestor inside
  the trash, are refused before anything moves
  (`test_delete_orphans_trash_refuses_when_trash_dir_is_a_file`,
  `test_delete_orphans_trash_refuses_dangling_symlink_ancestor`).

### Constraint syntax, `directory()` outputs and absolute paths

Three classes of input used to produce *silent* false orphans and are now pinned:
brace-quantified constraints (`{chrom,[0-9]{1,2}}`, at inline, rule and global
level — `test_cli_scan_brace_quantifier_constraint_is_live`), files inside a
`directory()` output including `.snakemake_timestamp`
(`test_cli_scan_files_inside_directory_output_are_live`), and outputs built from
an absolute path under the project (`test_cli_scan_absolute_output_under_project_is_live`).
Anything brace-shaped the parser cannot read now raises instead of being
escaped into a never-matching literal (`test_unparseable_brace_raises_pattern_error`,
`test_cli_scan_unparseable_pattern_exits_4`). The unused `walker.find_orphans`
entry point was removed, along with its 5 tests.

## Part 2 — Layered refusals in front of every deletion

Correctness can still be wrong — you might point the tool at the wrong
directory, or load the wrong config. So snakeprune treats deletion as
guilty-until-proven-safe. Each of the following guards is individually tested,
both that it fires when it should and that its override flag works when you
genuinely mean it.

1. **Dry-run by default.** Nothing is deleted unless you pass `--delete` (or
   `--trash`). The default run only lists. Tested: a plain scan leaves every
   file on disk.

2. **The "naughty directory" guard.** If you point at a directory whose name is
   a conventional Snakemake *input/config* location — `resources`, `config`,
   `profile`, `workflow`, `.snakemake`, or any name you add with
   `--naughty-dir` — snakeprune warns and refuses (exit 3), a dry run
   included, unless you pass `--allow-naughty-dir`
   (`test_cli_dry_run_refuses_naughty_dir_unless_allowed`). The refusal happens before
   the workflow is even loaded, so a fat-fingered `config` target can't get
   anywhere near a deletion.

3. **The empty-rules guard.** If the workflow loads but yields zero output
   patterns, every file would be reported as an orphan. snakeprune refuses to
   even scan in that state unless you pass `--allow-empty-rules`.

4. **The basename-mismatch guard.** If no rule writes under the directory you
   targeted (matched by its path relative to the workflow workdir or by its
   basename), that usually means you pointed at the wrong place.
   snakeprune refuses and tells you which prefixes the rules *do* write under,
   unless you pass `--allow-basename-mismatch`.

5. **The high-orphan-rate guard.** If more than a threshold fraction (default
   50%) of scanned files come back as orphans, that is a red flag for a config
   or environment problem rather than real cleanup. snakeprune warns and
   refuses, a dry run included, unless you pass `--allow-high-orphan-rate`
   (`test_cli_scan_warns_and_refuses_when_orphan_rate_high`,
   `test_cli_dry_run_refuses_high_orphan_rate_with_empty_stdout`). Files kept
   only as inputs are left out of the rate
   (`test_cli_orphan_rate_ignores_files_kept_only_as_inputs`). The threshold
   is configurable, the empty-directory case is handled without a divide-by-zero,
   and setting the threshold to 1.0 disables it — all tested.

6. **Confirmation before deleting.** In an interactive terminal you get a Y/N
   prompt; answering anything but yes aborts with nothing deleted. In a
   non-interactive context (a script, a pipe) snakeprune *refuses* unless you
   explicitly pass `--yes`, so it can never be surprised into a silent deletion
   by a cron job. Both the abort-on-no and proceed-on-yes paths are tested, as
   is the non-TTY refusal.

7. **Symlink and directory refusals at the point of deletion.** The deletion
   primitive itself refuses to remove a directory, and refuses to remove a
   symlink unless `--allow-symlinks` is set (and when it does remove a symlink,
   it removes the link, never the target — tested explicitly). With
   `--follow-symlinks` and no `--allow-symlinks`, a dry run refuses a symlink
   orphan just as `--delete` would, and in delete mode every check the
   deletion makes runs before anything is listed
   (`test_cli_dry_run_refuses_symlink_orphan_that_delete_would_refuse`,
   `test_cli_scan_symlink_orphan_delete_refuses_cleanly`,
   `test_cli_scan_trash_collision_refuses`, both asserting an empty stdout).

8. **All-or-nothing batch validation (the most recent hardening).** This is the
   one that closed a genuine data-loss bug. Deletion now validates *every*
   file in the batch against the directory and symlink guards *before removing
   anything*. Previously the tool deleted file by file, so a disallowed entry
   in the middle of the list would raise — but only after the valid files
   listed before it had already been unlinked. There is now a test that puts a
   good file ahead of a forbidden symlink and asserts the good file still
   exists after the refusal. At the CLI level, that refusal is turned into a
   clean `Refusing to delete: …` message and exit code 3, instead of an
   uncaught error and a stack trace.

9. **`--limit` caps the listing, never the walk.** `--limit N` lists at most N
   deletable orphans on stdout (ambiguous ones on stderr are not counted), but
   the whole tree is still walked, so every end-of-walk refusal sees all of it
   (`test_cli_limit_still_walks_everything_so_every_refusal_applies`,
   `test_cli_limit_caps_the_listing`,
   `test_cli_limit_counts_only_listed_deletable_orphans`). Passing it together with `--delete` or
   `--trash` is refused outright (exit 3), since that would delete files you
   were never shown. On its own, for a dry run, it stays legal.

10. **`--trash` as a reversible alternative, and it won't clobber itself.**
   Instead of unlinking, you can move orphans into a trash directory; the
   original relative structure is preserved under
   `<trash>/<results-dir-name>/…`, and the namespacing lets one trash directory
   serve multiple results directories without collisions. If a *previous* run
   already left a file at the same path in the trash, the move is refused (exit
   3) rather than silently overwriting it — otherwise the safety net would quietly
   destroy your earlier recovery copy, which is exactly the failure the trash is
   meant to prevent. The same pre-flight pass refuses when a parent of a target
   exists as a non-directory (`test_delete_orphans_trash_refuses_when_ancestor_is_a_file`,
   `test_cli_trash_ancestor_file_refuses_with_exit_3`; an existing directory
   parent is allowed). Like the deletion guards, this collision check runs in the
   all-or-nothing pre-flight pass, so one colliding orphan aborts the whole batch
   before anything has moved.

11. **`--trash` cannot point into the results tree.** A trash directory equal to,
   or beneath, the scanned results directory is refused (exit 3), since the next
   scan would report the trashed files as orphans
   (`test_cli_scan_trash_inside_results_dir_refuses`,
   `test_cli_scan_trash_equal_to_results_dir_refuses`).

12. **Partial deletion is reported honestly.** If a batch fails part-way,
   snakeprune stops, reports how many files were removed (or moved, with
   `--trash`), and exits 5 — including when the orphan list cannot be read
   back mid-batch; a failure while the batch is still being checked exits 3
   and says nothing was deleted
   (`test_delete_orphans_mid_batch_failure_reports_progress`,
   `test_cli_scan_delete_partial_failure_exits_5_with_count`,
   `test_delete_orphans_read_failure_mid_action_reports_progress`,
   `test_delete_orphans_read_failure_during_validation_is_plain_oserror`,
   `test_delete_orphans_trash_failure_message_says_moved`,
   `test_cli_scan_spool_read_failure_before_deleting_says_nothing_deleted`,
   `test_cli_scan_spool_read_failure_mid_trash_reports_count_and_verb`).

13. **`--summary` never deletes and never writes paths to stdout.** Combined
   with `--delete` or `--trash` it is refused (exit 3) and nothing is touched,
   because a per-directory table hides which files would go
   (`test_cli_scan_summary_refuses_deletion`, both flags). The table goes to
   stderr and stdout stays empty, so it cannot be piped into `rm`
   (`test_cli_scan_summary_replaces_per_file_listing`).

14. **The deletion list is never partial or garbled.** Orphans are spooled to a
   temporary file; names with newlines, tabs, decomposed accents and
   undecodable bytes round-trip byte-for-byte
   (`test_spool_round_trips_awkward_names_exactly`,
   `test_cli_scan_deletes_file_with_newline_in_name`), a truncated spool raises
   rather than yielding a short list (`test_spool_truncation_raises`), and a
   failed spool write exits 3 with nothing deleted
   (`test_cli_scan_spool_write_failure_deletes_nothing`). Deleting from a
   re-iterable (spooled) input still validates every entry before removing
   the first (`test_delete_orphans_reiterable_validation_failure_deletes_nothing`).

15. **The wildcard report's advice works.** For a rule with two adjacent
   unconstrained wildcards, the report names both
   (`test_cli_scan_names_rule_and_all_unconstrained_wildcards`); constraining
   only one leaves the stale file ambiguous, and constraining both makes it an
   ordinary orphan (`test_cli_scan_following_the_wildcard_advice_makes_a_plain_orphan`).
   A wildcard explicitly constrained to `.+` is not reported as unconstrained
   (`test_cli_scan_explicit_dotplus_constraint_not_reported_unconstrained`).

16. **`.snakepruneignore` protects what it names, and a typo is refused.**
   Directory, glob-directory and glob entries keep files out of the listing,
   `--delete` and `--trash` (`test_cli_ignore_file_protects_directory_from_listing_and_delete`,
   `test_cli_ignore_file_glob_dir_and_glob`); the file itself is never an
   orphan (`test_cli_ignore_file_itself_is_never_an_orphan`); a directory entry
   that does not exist refuses the scan
   (`test_cli_ignore_file_missing_directory_is_refused`); a glob that matched
   nothing refuses the run, dry run included
   (`test_cli_ignore_file_unmatched_glob_warns_and_refuses`); `!`
   negation is refused (`test_cli_ignore_file_negation_is_refused`). It cannot
   be bypassed by scanning a subdirectory
   (`test_cli_ignore_file_in_parent_refuses_deleting_a_subdirectory`) or
   misplaced in a subdirectory
   (`test_cli_nested_ignore_file_is_not_an_orphan_and_refuses`), and an
   existing directory is protected literally even if its name has glob
   characters or the entry lacks a trailing `/`
   (`test_cli_ignore_file_protects_glob_named_and_slashless_directories`).

17. **A file a rule reads is never deleted, even if no rule makes it.** A
   frozen input survives `--delete` while a look-alike that breaks the output's
   wildcard constraint is still listed
   (`test_cli_rule_inputs_are_live_even_if_nothing_produces_them`); an input
   directory protects its contents
   (`test_cli_rule_input_directory_protects_its_contents`); input functions,
   which cannot be resolved, are reported
   (`test_cli_input_functions_are_reported_as_unprotected`). Inputs never count
   towards the guards that ask whether the workflow writes here at all, so
   a directory rules only read from still fails the basename check
   (`test_cli_input_only_directory_still_fails_basename_guard`), and a
   workflow left with only `rule all` is still refused as empty
   (`test_cli_workflow_with_only_rule_all_inputs_is_still_empty`). Input
   matching stays fast with tens of thousands of expanded inputs
   (`test_input_matcher_scales_to_tens_of_thousands_of_inputs`).

### Fable review fixes

Nine findings from an external review, each pinned by a test that failed
before its fix:

- **`workdir:` honoured while parsing.** The Snakefile is parsed as `snakemake`
  would parse it, so parse-time `os.path.abspath(...)` under `workdir: "run"`
  resolves inside `run/`; the reported workdir is where parsing leaves the
  process, and a directive naming a missing directory is refused (exit 4),
  never created (`test_cli_workdir_directive_is_honoured_while_the_snakefile_is_parsed`,
  `test_cli_missing_workdir_directive_target_is_refused_not_created`,
  `test_extract_workflow_reports_the_directory_snakemake_ends_up_in`,
  `test_extract_workflow_follows_a_chdir_made_while_parsing`,
  `test_extract_workflow_relative_pipeline_dir_and_configfile`). An absolute
  rule path (output or input) outside the results dir with any wildcard
  refuses (exit 4) unless `--allow-wildcard-absolute-paths`, since a
  wildcard value may contain `/` (`<base>/{x}.dat` names
  `<base>/proj/results/live.dat`) and a symlink can lead it into the tree;
  a literal one is still dropped (outputs, with a warning) or skipped
  (inputs), unless it resolves into the tree (a symlink such as
  `<ext>/link -> <results>/sub`), when it is mapped there; one in another
  letter case is mapped only where the filesystem says the spellings are
  the same directory. `find_rule_patterns` takes the same override
  (`test_absolute_output_with_wildcard_only_in_final_component_is_refused`,
  `test_absolute_input_with_wildcard_only_in_final_component_is_refused`,
  `test_cli_absolute_output_with_wildcard_in_last_component_can_alias_results`,
  `test_cli_literal_absolute_path_that_is_a_symlink_into_results_is_live`,
  `test_cli_literal_absolute_input_that_is_a_symlink_to_results_protects_all`,
  `test_find_rule_patterns_accepts_the_wildcard_absolute_override`, (`test_absolute_output_with_wildcard_above_results_dir_is_refused`,
  `test_absolute_directory_output_containing_results_dir_is_refused`,
  `test_absolute_output_outside_results_dir_is_still_dropped_with_warning`,
  `test_absolute_input_with_wildcard_directory_elsewhere_is_refused`,
  `test_allow_wildcard_absolute_paths_skips_with_a_warning`,
  `test_cli_absolute_output_with_wildcard_dir_through_symlink_refuses`,
  `test_cli_absolute_input_with_wildcard_dir_has_an_override`,
  `test_absolute_output_in_another_case_is_mapped_when_the_filesystem_agrees`,
  `test_absolute_output_in_another_spelling_of_another_directory_is_not_mapped`).
- **Nested ignore files cannot hide.** The walker reports every entry named
  like the ignore file, in any letter case and of any type, before its
  symlink, exclude and glob filters; the CLI refuses for each one other than
  the loaded top-level file
  (`test_iter_results_files_reports_watched_name_of_any_type_and_case`,
  `test_cli_nested_ignore_file_symlink_refuses`,
  `test_cli_nested_ignore_file_broken_symlink_refuses`,
  `test_cli_nested_ignore_file_hidden_by_ignore_glob_refuses`,
  `test_cli_nested_ignore_directory_name_refuses`,
  `test_cli_nested_ignore_file_case_variant_refuses`,
  `test_cli_top_level_ignore_file_case_variant_is_honoured_not_listed`,
  `test_cli_second_top_level_ignore_file_variant_refuses` — the last two
  skip on case-sensitive and case-insensitive filesystems respectively —
  and `test_cli_top_level_ignore_variant_that_was_not_loaded_refuses`, which
  runs anywhere).
- **Wildcard constraints are a union over the products.** Every output, log,
  benchmark and input of a rule accepts, for each wildcard, the union of its
  constraints over the rule's outputs, logs and benchmarks: Snakemake picks a
  job by matching a requested file against any of them (`Rule.products`) and
  formats every path with the job's values (`test_input_wildcard_accepts_union_of_output_constraints`,
  `test_every_output_accepts_union_of_output_constraints`,
  `test_output_union_of_two_constraints_is_alternation`,
  `test_output_union_keeps_constraint_that_spans_slash_in_strict_build`,
  `test_single_constraint_regex_is_unchanged`,
  `test_cli_inputs_and_outputs_take_union_of_output_constraints`,
  `test_cli_explainer_names_wildcard_left_free_by_one_output`,
  `test_log_paths_widen_the_union_since_they_decide_job_wildcards`,
  `test_cli_log_request_decides_wildcards_so_union_includes_logs`).
- **A dry run refuses wherever `--delete` would refuse over live files**,
  with exit 3 and an empty stdout; a refused `--summary` prints no table
  either (`test_cli_dry_run_refuses_high_orphan_rate_with_empty_stdout`,
  `test_cli_summary_refusal_prints_no_table`,
  `test_cli_dry_run_refuses_while_snakemake_locks_exist`,
  `test_cli_dry_run_refuses_nested_ignore_file`,
  `test_cli_dry_run_refuses_unmatched_ignore_glob`,
  `test_cli_dry_run_refuses_ancestor_ignore_file`,
  `test_cli_dry_run_refuses_nested_ignore_file_hidden_by_ignore_glob`,
  `test_cli_dry_run_refuses_symlink_orphan_that_delete_would_refuse`,
  `test_cli_dry_run_refuses_naughty_dir_unless_allowed`,
  `test_cli_dry_run_refuses_scanning_the_workdir`,
  `test_cli_dry_run_refuses_filesystem_root`). Each of the ancestor-ignore,
  naughty-dir, filesystem-root and ignore-before-`--ignore` tests was checked
  to fail when its own gate is removed, so no other guard supplies its exit
  code.
- **Case-variant ignore file names** are recognised everywhere (see the
  nested-ignore tests above, and `test_ancestor_ignore_file_case_variant_is_found`).
- **Input-only files do not dilute the orphan rate**
  (`test_cli_orphan_rate_ignores_files_kept_only_as_inputs`).
- **Unusable inputs that may lie in the results tree are refused** (exit 4),
  and those plainly elsewhere are skipped
  (`test_absolute_input_with_wildcard_above_results_dir_is_refused`,
  `test_absolute_input_outside_results_dir_is_skipped_silently`,
  `test_unparseable_input_inside_results_tree_is_refused`,
  `test_unparseable_input_outside_results_tree_is_skipped`,
  `test_input_with_unresolvable_dotdot_is_refused`,
  `test_input_naming_the_working_directory_is_refused`,
  `test_cli_absolute_input_that_may_lie_in_results_refuses`).
- **Failure messages tell validation from mid-deletion** (see guard 12).
- **Ancestor ignore files are found through symlinks**, checking the
  ancestors of both the lexical and the resolved path
  (`test_ancestor_ignore_file_found_through_symlinked_directory`,
  `test_ancestor_ignore_file_found_by_resolved_path`,
  `test_cli_ancestor_ignore_file_seen_through_symlinked_results_dir`).

### Round-4: one mechanism for symlink aliasing

Earlier rounds patched aliasing case by case; round 4 replaced that with
one mechanism.

- **Literal prefixes are placed by identity.** Every rule path's literal
  part is joined to the real workdir, realpath'd (following multi-hop
  chains), and compared with the results dir and its ancestors by
  `(st_dev, st_ino)`. If it lands in the tree, the path is matched re-rooted
  there as well as under its own spelling. Lookups are cached per distinct
  directory (a literal file costs one `lstat` beyond its directory). The
  six reproduced routes are regression tests that failed before the change:
  `test_alias_1_symlink_inside_results_in_literal_prefix`,
  `test_alias_2_symlink_to_other_letter_case_of_results` (skips on a
  case-sensitive filesystem), `test_alias_3_two_hop_symlink_chain`,
  `test_alias_4_symlink_under_dot_snakemake`,
  `test_alias_5_workdir_is_results_dir`,
  `test_alias_6_symlinked_workdir_and_leading_dotdot`. A literal directory
  output naming an ancestor of the results dir refuses even with the
  wildcard override (`test_absolute_directory_output_containing_results_dir_is_refused`),
  and another directory with a similar spelling is never mapped
  (`test_absolute_output_in_another_spelling_of_another_directory_is_not_mapped`).
- **Symlinked directories inside the tree** that lead into, onto or above
  it refuse unless `--allow-results-aliases` (tests 1 and 5 above).
- **Links a wildcard can pass through outside the tree** are looked for
  only under the resolved literal prefixes of relative wildcard paths that
  start outside the tree
  (`test_alias_link_below_a_wildcard_prefix_outside_results_refuses`,
  `test_cli_symlink_in_workdir_aliasing_results_refuses`), so unreachable
  links and a results dir scanned by its real path no longer refuse
  (`test_alias_scan_only_covers_wildcard_prefixes_outside_results`,
  `test_alias_scan_by_real_path_of_symlinked_results_dir`,
  `test_cli_results_dir_given_through_a_symlink_is_not_an_alias`,
  `test_cli_symlinked_ancestor_on_the_way_in_is_not_an_alias`,
  `test_cli_alias_guard_ignores_broken_links_snakemake_dir_and_unrelated_links`).
- **Follow-ups.** A directory output or input whose literal part is above
  the results dir, and which cannot be matched under its own spelling
  (absolute, or leaving the workdir), refuses whatever its wildcards or
  flags (`test_directory_output_with_wildcard_above_results_refuses_even_with_override`,
  `test_absolute_input_with_wildcard_whose_prefix_is_above_results_refuses`);
  a relative one inside the workdir is matched as written and still protects
  what it covers (`test_relative_root_wildcard_input_and_directory_are_matched_not_refused`); and
  on-disk names spliced into re-rooted patterns keep their braces literal
  (`test_rerooted_on_disk_name_with_braces_stays_literal`,
  `test_doubled_braces_are_literal_braces`,
  `test_input_matcher_literal_name_with_escaped_brace_matches_on_disk_name`).
- **Unsupported, and untested by design:** a symlinked file inside the tree
  matched by a wildcard; a wildcard-matched link whose
  chain leaves and re-enters the tree through a directory outside every
  scanned prefix; hard links.

### Messages

- **The line before removal names the action and a readable size**: "About
  to move N file(s) (2.0 MB) to the trash at 'DIR'." under `--trash`,
  "About to delete N file(s) (1.5 KB)." under `--delete`
  (`test_cli_confirmation_names_the_action_and_a_readable_size`).
- **Progress lines quote their paths**, so scanning `.` reads
  "from '.'..." rather than running the path into the ellipsis
  (`test_cli_progress_quotes_paths_so_dot_is_readable`).

## The headline data-loss invariants

Two tests exist specifically to be the thing you point a sceptic at. They do
not test a clever edge case; they test the boring promise the tool makes.

- **Live files survive a real delete.** With live and orphan files sitting side
  by side in the same directory, an actual `--delete` removes only the orphan
  and leaves every live file in place. (Most other delete tests use a directory
  containing only orphans; this one deliberately mixes them, because the
  false-positive deletion is the catastrophe worth pinning down.)

- **The deleted set equals the reported set.** Over a nested, multi-rule tree,
  the dry-run lists exactly the orphans and no live file (and, where
  `--delete` would refuse, the dry run refuses too and lists nothing); then a real `--delete`
  is run and the *surviving* tree is asserted to equal the live set exactly.
  This proves two things at once: nothing that was reported as live was touched,
  and nothing that was reported as an orphan survived. There are no surprise
  deletions beyond the list you were shown.

Two further tests pin the quiet, boring cases that a careful operator relies on:

- **`--delete` with nothing to delete is a clean no-op.** When every file is
  live, `--delete` skips the confirmation prompt and the non-interactive refusal
  entirely and exits 0 with everything in place — it does not stall waiting for a
  yes, and it does not error.

- **Deleting twice is safe.** A second `--delete` over an already-cleaned tree
  finds zero orphans and exits cleanly, leaving the live files untouched. Re-runs
  don't compound.

## What is NOT yet covered (read this part too)

Trust comes from knowing the edges, so here are the gaps that remain:

- **Case-insensitive filesystems** (e.g. default macOS) and **dotfiles**: the
  matcher is case-sensitive and the walker includes dotfiles. The
  `--exclude-dir` spelling check, the ignore file's name, and absolute rule
  paths in another letter case have dedicated tests; the rest is by
  inspection rather than by proof. Some ignore-file case tests can only run
  on one kind of filesystem and skip on the other.
- **Absolute rule paths with any wildcard** are refused by default wherever
  they point, because snakeprune cannot rule out a
  wildcard value or symlink leading into the results tree;
  `--allow-wildcard-absolute-paths` drops them with a warning and hands that
  judgement to the user.

- **Files no rule declares** are outside what any test can prove: a file
  the workflow writes without declaring it is an orphan by definition, even
  if a later rule reads it (see *Undeclared files* in
  [safety.md](safety.md#limitations)). A dry-run trial on a real pipeline
  found tens of thousands of these; `.snakepruneignore` is the defence.

Apart from that last one, none of these are believed to cause silent data loss today, but they are the
honest next targets if you want the suite to be airtight.

## How to convince yourself in five minutes

1. `PATH=.venv/bin:$PATH python -m pytest -q` — expect all green.
2. Open `tests/test_cli.py` and read
   `test_cli_scan_delete_removes_exactly_the_reported_orphans`. It is the whole
   safety argument in one readable function.
3. Open `tests/test_delete.py` and read
   `test_delete_orphans_validates_whole_batch_before_deleting_any`. Temporarily
   break the fix (revert `delete.py` to delete file-by-file) and watch that test
   go red — that is the proof the test is real and not decorative.
