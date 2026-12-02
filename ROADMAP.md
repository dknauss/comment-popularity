# Comment Popularity Modernization Roadmap

## Purpose

Define a fork-owned backlog for modernizing Comment Popularity while staying aligned with the existing plugin structure and WordPress coding standards.

## Workflow Direction (Current)

The active workflow for this repository is fork-first. `dknauss/comment-popularity` `develop` is the canonical integration branch, and `humanmade/comment-popularity` is a read-only reference repo for this workflow. See `FORK_FIRST_POLICY.md` for the authoritative working process.
WordPress.org distribution is currently closed for this plugin (closed on March 3, 2021), so roadmap execution does not include SVN/.org release steps.

## Guardrails

- Follow the WordPress Coding Standards already called out in `CONTRIBUTING.md`.
- Prefer small PRs that change one concern at a time.
- Preserve existing public behavior, hooks, options, and template helpers unless a bug fix requires a narrowly scoped change.
- Avoid new runtime dependencies unless they are required for fork maintenance.
- Use the repo's existing tooling where possible: Composer, PHPUnit, Grunt, and `bin/install-wp-tests.sh`.

## Current Baseline

- This repository is a traditional WordPress plugin, not a block plugin or modern JS app.
- The most urgent problems are correctness and data integrity, not feature expansion.
- The current fork checkout does implement Wilson scoring, ranking-mode settings, and a GitHub Actions quality workflow, so roadmap items should treat those as existing fork behavior.
- Wilson work in the fork is now primarily stabilization work: keep legacy weight, author karma, Wilson metadata, callback behavior, and tests in sync rather than reintroducing Wilson as a new feature.
- Runtime support declarations are aligned on PHP `8.2`: the plugin bootstrap, class constant, `composer.json`, CI workflow, and fork docs all describe the same floor.
- The PHPUnit suite depends on the WordPress test library bootstrap in `/tmp/wordpress-tests-lib`, which must be installed before tests can run.

## Phase 1: Correctness And Data Integrity

Ship the smallest bug fixes that protect stored vote state and prevent user-facing fatals.

### Backlog

1. Persist empty member vote state when the final logged vote is removed.
2. Preserve all guest vote records on single-site installs instead of overwriting the entire option with the current visitor's data.
3. Make guest vote retrieval null-safe so first-time visitors do not trigger warnings in rendering or voting flows.
4. Guard the AJAX callback when no visitor object is initialized and return a structured error instead of a fatal.
5. Validate that `comment_id` resolves to a real comment before processing a vote.
6. Use `comment->user_id` for author karma updates when available, instead of relying on comment author email alone.

### Acceptance Criteria

- No fatal error when an unauthenticated request hits the vote endpoint while guest voting is disabled.
- Guest voting does not erase other guests' recorded votes.
- Direct vote switching leaves stored state consistent without a neutral state.
- Added regression tests cover each fixed bug.

### Likely File Scope

- `inc/class-comment-popularity.php`
- `inc/class-visitor.php`
- `tests/test-comment-popularity.php`
- `tests/test-visitor.php`

## Phase 2: Server-Side Voting Rules

Move vote integrity checks out of the browser and into the backend so the plugin behaves correctly under direct POSTs and repeated requests.

### Backlog

1. Enforce duplicate-vote and vote-transition rules on the server.
2. Normalize vote transitions so `upvote` and `downvote` update comment weight and author karma exactly once per state change.
3. Return stable error codes and payloads for invalid transitions.
4. Align guest and member validation paths where behavior should match.

### Acceptance Criteria

- Repeated identical votes do not keep increasing or decreasing karma.
- Same-arrow duplicate clicks do not change stored state.
- The existing client script remains compatible with the response contract.
- Tests cover the full transition matrix: none to upvote, none to downvote, upvote to downvote, downvote to upvote, and duplicate same-vote rejection.

### Likely File Scope

- `inc/class-comment-popularity.php`
- `inc/class-visitor.php`
- `js/voting.js`
- `tests/test-comment-popularity.php`

## Phase 3: PHP Compatibility And Standards Cleanup

Reduce avoidable warnings, deprecations, and standards drift without changing the plugin's architecture.

### Backlog

1. Keep the declared PHP support floor reconciled across `comment-popularity.php`, `HMN_CP_REQUIRED_PHP_VERSION`, `composer.json`, CI, and release docs as modernization continues.
2. Fix PHP 8+ deprecations such as optional parameters preceding required parameters.
3. Sanitize and unslash request data consistently in AJAX and admin save handlers.
4. Clean up rendering issues such as misused escaping helpers and null-unsafe array access.
5. Fix the experts widget admin include path.
6. Switch Gravatar URLs to HTTPS.
7. Make uninstall routines prefix-safe and complete capability cleanup.

### Acceptance Criteria

- Version declarations, Composer constraints, CI targets, and release notes agree on the supported PHP floor.
- Core PHP files lint cleanly on a current PHP runtime without plugin-specific deprecation notices.
- PHPCS findings move toward a clean WordPress-standard baseline.
- Uninstall does not hardcode the comments table name.

### Likely File Scope

- `comment-popularity.php`
- `admin/class-comment-popularity-admin.php`
- `composer.json`
- `inc/class-comment-popularity.php`
- `inc/helpers.php`
- `inc/widgets/experts/class-widget-experts.php`
- `.github/workflows/*`
- `README.md`
- `CONTRIBUTING.md`
- `CHANGELOG_UNRELEASED.md`
- `uninstall.php`

## Phase 4: Test Foundation

Make the existing test suite credible before expanding the plugin's scope.

### Backlog

1. Fill `tests/test-visitor.php` with member and guest persistence tests.
2. Add AJAX regression tests for nonce failure, missing visitor, invalid comment ID, and invalid vote type.
3. Add vote transition tests for duplicate votes and direct-switch behavior.
4. Document the local WordPress test bootstrap and coverage workflow in the repo, including `composer test:setup`, `composer test:integration`, `composer test:coverage`, clover output, and the enforced threshold.
5. Tighten PHPUnit configuration once the suite is stable enough to run cleanly.

### Acceptance Criteria

- The repo documents how to install the WordPress test library, run PHPUnit locally, and generate coverage locally.
- The main bug fixes in Phases 1 and 2 are covered by automated tests.
- Contributors can reproduce the test environment using the repo's own scripts.

### Likely File Scope

- `tests/bootstrap.php`
- `tests/test-comment-popularity.php`
- `tests/test-visitor.php`
- `README.md`
- `CONTRIBUTING.md`

## Phase 5: Tooling And CI

Add the smallest possible automation layer that supports upstream maintenance.

### Backlog

1. Define a repeatable lint command for WordPress Coding Standards.
2. Add Composer scripts for the supported local quality commands if upstream maintainers want them.
3. Replace or supplement legacy Travis-only automation with a modest GitHub Actions workflow.
4. Keep the matrix small and realistic for an upstream plugin: one modern PHP target first, then expand only if the suite is stable.
5. Re-evaluate whether `bin/php-runtime.sh` is still needed after the Twig 3 upgrade; keep it only if it solves a reproducible host-runtime failure.

### Acceptance Criteria

- A contributor can run lint and tests with documented commands.
- CI uses the same commands documented in the repo.
- CI introduction does not block upstream review with an oversized matrix or unrelated refactors.
- Wrapper behavior and wrapper documentation match a reproducible local compatibility need.

### Likely File Scope

- `composer.json`
- `phpunit.xml`
- `.travis.yml`
- `.github/workflows/*`
- `bin/php-runtime.sh`
- `README.md`
- `CONTRIBUTING.md`
- `CHANGELOG_UNRELEASED.md`

## Phase 6: Documentation And Release Readiness

Close the loop after the code and tests are credible.

### Backlog

1. Update README installation, testing, and extension guidance to match the current code.
2. Record fixed bugs and modernization work in the changelog.
3. Document any supported-version decisions that were made during modernization.
4. Keep the roadmap updated as backlog items land in the fork.

### Acceptance Criteria

- The README reflects the actual plugin behavior and supported contributor workflow.
- Each completed roadmap item has a matching changelog or release-note decision.
- The roadmap can be used as an issue and PR sequencing guide.

## Phase 7: Fork-Specific Modernization (Explicit PHP Floor, PSR-4, PHPStan)

This phase is fork-only work that goes beyond the stabilization scope of Phases 1–6. The fork now explicitly targets PHP `8.2`, so this phase is about sustaining that baseline while continuing PSR-4 autoloading work and static-analysis maintenance.

### Backlog

1. Keep PHP `8.2` as the enforced minimum in `composer.json`, runtime guards, and the CI matrix.
2. Add PSR-4 autoload mapping for the `CommentPopularity` namespace in `composer.json`.
3. Add namespace declarations to class files and update the bootstrap to use the Composer autoloader.
4. Maintain PHPStan with WordPress stubs and keep the baseline/CI job aligned with the fork runtime floor.

### Completed In Phase 8

- Experts widget Gravatar URLs now use HTTPS.
- `get_experts()` now initializes and returns an empty array safely when no experts exist.

### Acceptance Criteria

- `composer.json` requires `"php": "^8.2"` and CI only tests PHP 8.2+.
- `composer dump-autoload` generates working PSR-4 autoloading for `CommentPopularity\` classes.
- The plugin boots and passes all existing tests using the Composer autoloader.
- PHPStan runs at level 5+ with a committed baseline; CI fails on new errors above baseline while staying aligned to PHP `8.2`.

### Likely File Scope

- `composer.json`
- `comment-popularity.php`
- `inc/class-comment-popularity.php`
- `inc/class-visitor.php`
- `admin/class-comment-popularity-admin.php`
- `phpstan.neon`
- `.github/workflows/quality.yml`

### Plans

- [x] 07-01-PLAN.md — Remaining bug fixes and PHP 8.2 minimum declaration
- [x] 07-02-PLAN.md — PHPStan setup and CI integration
- [x] 07-03-PLAN.md — PSR-4 autoloading migration

## Phase 8: Post-Review Remediation

This phase consolidates the remaining review findings into one fork-first execution plan. It does not add Wilson as new product work; it closes the remaining correctness, lifecycle, coverage, and planning gaps around the already-implemented fork baseline.

### Backlog

- [x] Remove email fallback from author-karma attribution so only registered comment `user_id` values can mutate user karma.
- [x] Make uninstall cleanup multisite-safe for blog-scoped prefs and guest vote storage.
- [x] Retire the unused vote-interval hook and keep duplicate-vote rejection/state-transition rules as the canonical server policy.
- [x] Add direct callback-level regression coverage for the public vote AJAX endpoint and guest persistence paths.
- [x] Fix the remaining experts widget defects: undefined empty-state return value and insecure Gravatar URL.
- [x] Reconcile roadmap/export/release docs so they describe the fork's actual execution state instead of the old upstream queue.

### Acceptance Criteria

- Author karma, helper behavior, and tests all use `comment->user_id` consistently.
- Multisite uninstall removes blog-scoped plugin state.
- Public callback coverage is non-zero and guest persistence is tested.
- Experts widget fixes are landed and covered.
- Wilson remains documented as existing fork behavior.
- The roadmap becomes the canonical remediation source for the fork.

### Plans

- [x] 08-01-PLAN.md — Comprehensive remediation backlog after full consistency review
- [x] 08-02-PLAN.md — TDD coverage matrix and execution order for Phase 8 remediation

## Phase 9: Moderation Signals

This phase turns votes into signals that route comments to human moderators, without replacing moderation. The criteria come from "A Proper Comment System for WordPress: Twenty Simple Suggestions" (wpyeg.org, August 2025) and its comment thread. Only the voting-related criteria belong here. Comment-submission rules from that post (throttling, length limits, the Website field, Markdown preview, edit windows) are out of scope for this plugin.

### Backlog

1. [#40](https://github.com/dknauss/comment-popularity/issues/40) Reject votes on unapproved or non-public comments. `is_vote_valid()` currently checks only that the comment exists.
2. [#41](https://github.com/dknauss/comment-popularity/issues/41) Add a votable-comment-types policy, defaulting to `comment`, and keep fediverse reactions (likes, reposts, mentions) separate from upvotes.
3. [#42](https://github.com/dknauss/comment-popularity/issues/42) Add tests showing that weight ranking keeps replies under their parents with threading on or off.
4. [#36](https://github.com/dknauss/comment-popularity/issues/36) Add a vote display mode setting (`net`, `split`, or `hidden`) built from existing comment meta. `net` stays the default.
5. [#37](https://github.com/dknauss/comment-popularity/issues/37) Hold a comment for moderation when its downvote count reaches a configurable threshold (disabled by default).
6. [#38](https://github.com/dknauss/comment-popularity/issues/38) Email moderators when a comment is held by votes, with context and action links.
7. [#39](https://github.com/dknauss/comment-popularity/issues/39) Let visitors report comments, separately from downvotes, through the same hold-and-notify path.

Items 1–3 harden existing behavior and come first. Items 5–7 depend on each other in order.

### Acceptance Criteria

- Default behavior for existing sites is unchanged: net display, no threshold, and no reporting until enabled.
- Every new rule is enforced server-side, following Phase 2's transition discipline, with stable error codes.
- Votes and reports can hold a comment for review, but never trash, spam, or delete it.
- Nothing in this phase needs a REST/block-editor rewrite or a visual redesign. Both remain deferred.

### Likely File Scope

- `inc/class-comment-popularity.php`
- `inc/class-visitor.php`
- `inc/templates/voting-system.html`
- `admin/class-comment-popularity-admin.php`
- `js/voting.js`
- `tests/`
- `docs/current-metrics.md` (test counts)

## Phase 10: Private Feedback and Grades

Adapted from Boone Gorges's [WP Grade Comments](https://wordpress.org/plugins/wp-grade-comments/) (GPL; credit it in the readme), which lets instructors leave private feedback and grades on posts. Here it serves editorial and teaching sites alike: a comment only the post's author and editors can see, optionally carrying a grade.

### Backlog

1. Add a "Make this comment private" option to the reply form for users who can moderate comments. A private comment, and every reply threaded under it, is visible only to moderators and the post's author: on the front end, in feeds, in REST and comment counts, and in notification email.
2. Keep private comments out of voting and karma entirely: no vote controls, no score, and no effect on the commenter's karma. This extends Phase 9 item 1 (reject votes on non-public comments).
3. Optional grade field on a moderator's comment, shown only to moderators and the post's author, even when the comment itself is public.
4. A post-author view of their private feedback and grades, and a moderator list across posts.
5. Settings to turn private comments and grades on separately, both off by default.

### Acceptance Criteria

- Default behavior for existing sites is unchanged; nothing appears until enabled.
- Privacy is enforced server-side on every read path (template, feed, REST, counts, email), with tests for each, not by hiding markup.
- Private comments can never be voted on, ranked, or counted toward karma.
- Uninstall removes the privacy and grade meta.

### Likely File Scope

- `inc/class-comment-popularity.php`
- `inc/templates/voting-system.html`
- `admin/class-comment-popularity-admin.php`
- `tests/`

## Branch Status (Phases 1–5)

The branch status below reflects fork execution scaffolding, not an upstream export queue.

| Branch | Covers | Status |
|--------|--------|--------|
| `codex/core-correctness` | Phase 1 + Phase 2 | Ready for fork integration |
| `codex/fix-comment-sort-signature` | Phase 3 (sort signature) | Ready, stacked on above |
| `codex/wpcs-modernization` | Phase 3 (WPCS cleanup) + Phase 5 (PHPCS config) | Ready, stacked |
| `codex/ci-quality` | Phase 5 (GitHub Actions CI) | Ready, stacked |
| `codex/wilson-activation` | Historical draft only | Obsolete: Wilson already ships in the fork |

## Deferred Until Core Bugs Are Resolved

These are not good first fork priorities for this codebase:

- Reworking Wilson score or ranking-mode behavior that already ships in the fork.
- Performance caching or async recalculation work.
- REST API or block-editor rewrites.
- Visual redesign of the voting UI.
- Raising minimum supported WordPress or PHP versions without explicit fork release intent.

## Recommended Execution Sequence

1. `fix(visitor): persist empty member state and preserve guest vote storage`
2. `fix(ajax): guard missing visitors and invalid comments`
3. `fix(voting): enforce vote transition rules server-side`
4. `chore(compat): PHP 8 and WPCS cleanup`
5. `test(visitor): add visitor and AJAX regression coverage`
6. `chore(ci): document local test setup and add minimal quality automation`

## Definition Of Done For This Roadmap

- The highest-risk voting bugs are fixed first.
- Each phase can be delivered through focused pull requests against this fork.
- Changes follow WordPress Coding Standards and do not depend on speculative upstream coordination.
- Phase 7 (fork-specific modernization) is tracked separately and does not block fork releases.
- The roadmap stays grounded in the code that actually exists in this repository.
