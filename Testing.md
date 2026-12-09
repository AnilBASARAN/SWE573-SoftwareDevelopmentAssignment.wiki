# Testing

## How to run

```bash
python manage.py test crafts -v 2                       # backend
cd frontend && npm test && npm run build && npm run lint  # frontend
```

CI runs both on every push and pull request: [.github/workflows/tests.yml](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/.github/workflows/tests.yml) · [Actions](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/actions).

## Results

| Result | Link |
| --- | --- |
| Backend, verbose (final, v0.9) | [deliverables/test-results/backend-tests.txt](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/deliverables/test-results/backend-tests.txt) |
| Frontend unit tests, type-check build, lint (final) | [deliverables/test-results/frontend-tests-build-lint.txt](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/deliverables/test-results/frontend-tests-build-lint.txt) |
| Backend after the MVP presentation (14 tests, 05.12.2026) | [docs/test-results/m2-review-backend-tests-verbose.txt](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/test-results/m2-review-backend-tests-verbose.txt) |
| Backend at the MVP (11 tests, 30.11.2026) | [docs/test-results/m2-backend-tests-verbose.txt](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/test-results/m2-backend-tests-verbose.txt) |
| Frontend build and lint at the MVP | [docs/test-results/m2-frontend-build-lint.txt](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/test-results/m2-frontend-build-lint.txt) |

Re-run on 10.12.2026 against `v0.9`: **16 backend tests, all passed.**

## Automated tests

| Area | Tests |
| --- | --- |
| Listing and creation | [test_public_listing](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L13) · [test_anonymous_creation_denied](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L16) · [test_authenticated_creation](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L19) |
| Location and privacy | [test_invalid_coordinates](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L30) · [test_coordinates_are_rounded_for_privacy](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L35) |
| Accounts | [test_registration_and_login](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L44) · [test_logout_revokes_token](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L76) |
| Ownership | [test_owner_permissions](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L51) · [test_legacy_craft_cannot_be_claimed](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L68) |
| Content | [test_reusable_tags](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L85) · [test_production_and_volume](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L101) · [test_category_suggestion_requires_approval](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L114) · [test_craft_parts](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L126) · [test_part_weight_and_volume_are_optional](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_api.py#L148) |
| Photos | [test_uploaded_photo_is_stored_in_database_and_served](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_storage.py#L11) |
| Demo data | [test_seed_is_idempotent_and_attaches_photos](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/test_seed.py#L15) |
| Frontend search | [frontend/tests/search.test.ts](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/frontend/tests/search.test.ts) (Turkish letters and accents, tags and parts, all words must match, material filter) |
| Frontend units | [frontend/tests/units.test.ts](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/frontend/tests/units.test.ts) (grams, litres, empty values) |

## User tests

The user-test plan (UT-01…UT-06) is in the [MVP report §7](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/reports/m2_basaran.md#7-test-plan-and-results). Results of the final user tests are reported in the final report.

## Checks recorded on 10.12.2026 (against v0.9, no code changes)

| Check | Result |
| --- | --- |
| Login with a wrong password / unknown user / missing password | HTTP 400 and no token in all three cases (recorded in [#8](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/issues/8)) |
| `pip-audit -r requirements.txt` | No known vulnerabilities |
| `npm audit --omit=dev` (shipped frontend) | 0 vulnerabilities |
| `npm audit` (including dev tools) | 8 advisories (7 moderate, 1 critical) in the ESLint toolchain only (`typescript-eslint`, `minimatch`, `cross-spawn`); they do not reach the deployed build; not changed because of the code freeze (recorded in [#13](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/issues/13)) |

## Not covered by automated tests

| Area | Why |
| --- | --- |
| React components and map interaction | No component test setup; checked manually |
| End-to-end browser flows | Not automated |
| Invalid-credential login | Behaviour checked manually (above), no permanent test |
| Performance / load | Free hosting tier; not a requirement |

Coverage discussion: [milestone-review.md §5](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/milestone-review.md#5-test-coverage).
