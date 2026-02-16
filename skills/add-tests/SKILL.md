---
name: add-tests
description: "Write tests for changed code and iterate until coverage target is met. Auto-detects test framework, writes tests following project conventions, runs coverage, and repeats until the target (default 80%) is reached."
---

| Property | Value |
|----------|-------|
| **name** | add-tests |
| **description** | Write tests for changed code and iterate until coverage target is met. Auto-detects test framework, writes tests following project conventions, runs coverage, and repeats until the target (default 80%) is reached. |
| **argument-hint** | `[--staged \| --uncommitted \| --branch] [--target N]` |
| **disable-model-invocation** | true |
| **allowed-tools** | Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion |

# Test My Code

Write tests for changed code and iterate until coverage reaches the target threshold. Auto-detects the test framework, follows existing project conventions, and loops until coverage is met.

## Workflow

### 1. Parse Arguments

Parse `$ARGUMENTS` for switches:

**Scope switches** (mutually exclusive — pick one, default is diff against master):

| Switch | Command | Scope |
|--------|---------|-------|
| *(default, no flag)* | `git diff --name-only master` | Full diff against master |
| `--staged` | `git diff --cached --name-only` | Staged files only |
| `--uncommitted` | `git diff --name-only HEAD` | All uncommitted changes |
| `--branch` | `git diff --name-only master...HEAD` | Branch commits only |

**Coverage target:**

| Switch | Default | Description |
|--------|---------|-------------|
| `--target N` | 80 | Minimum coverage percentage to achieve |

If no `--target` is provided, default to **80%**.

### 2. Get Changed Files

Run the selected git command to get the list of changed files.

**Filter to testable source files only** — exclude:
- Test files themselves (files in `*Test/`, `*Tests/`, `*test*/`, `tests/` directories or with `Tests.cs`, `test_`, `.test.`, `.spec.` in the filename)
- Documentation (`.md`, `.txt`, `.rst`)
- Images, binaries, and non-code assets (`.png`, `.jpg`, `.bin`)
- Data-only files (`.json`, `.yaml`, `.yml`, `.xml`, `.csv`) unless they contain executable logic
- Build/CI files (`.yml` in `.pipelines/`, `.github/`)
- Solution/project config only files (`.slnx`, `.props` unless they contain code)

If the filtered file list is empty, stop and tell the user:
> No testable source files found in the changed files for the selected scope.

Display the filtered source file list to the user.

### 3. Detect Test Framework and Coverage Tooling

Scan the repository to auto-detect the test framework and coverage tooling.

#### .NET / C# Detection

Look for `.csproj` files in test projects and check `<PackageReference>` elements:

**Test framework:**
- `xunit` → xUnit
- `NUnit` → NUnit
- `MSTest.TestFramework` → MSTest

**Assertion library:**
- `FluentAssertions` → use `.Should()` style alongside native assertions

**Mocking library:**
- `Moq` → use `new Mock<IInterface>()` pattern
- Also check for custom mock classes in `Mocks/` directories within test projects

**Coverage tool:**
- Check if `coverlet.msbuild` or `coverlet.collector` is referenced in test `.csproj`
- If NOT referenced, inform the user and ask before adding:
  > coverlet is not referenced in the test project. To enable coverage, I need to add `coverlet.msbuild`. Proceed?

#### Python Detection

- Look for `pyproject.toml` with `[tool.pytest]` or `pytest.ini`
- Check for `pytest-cov` in requirements
- If `pytest-cov` is not installed, ask the user before adding

#### JavaScript/TypeScript Detection

- Look for `jest.config.*`, `vitest.config.*`, or test config in `package.json`
- Coverage: `--coverage` flag (jest/vitest) or `nyc` (mocha)

Display detected framework to the user for confirmation.

### 4. Map Source Files to Test Projects and Files

**Test files MUST go in the correct test project, not alongside source files.**

#### Discovering the Test Project

1. Look at existing test project directories adjacent to or near the source project
2. Common patterns: source at `ProjectName/` → test at `ProjectNameTest/` or `ProjectNameTests/`
3. Verify by checking for `.csproj` with test framework references
4. If no test project exists for a source project, **ask the user** before creating one

#### Determining Test File Path

1. **First**, search the test project for existing test files that already cover the source class (by import, class name reference, or naming convention)
2. If found → extend those files
3. If not found → determine the path by:
   - Checking the test project's directory structure for similar organizational patterns
   - Mirroring the source file's subdirectory path within the test project
   - Appending `Tests` to the class/file name

**Example mappings (dummy names):**
- Source: `MyApp/Services/OrderService.cs` → Test: `MyAppTest/Services/OrderServiceTests.cs`
- Source: `MyApp/Controllers/ProductController.cs` → Test: `MyAppTest/Controllers/ProductControllerTests.cs`
- Source: `SharedLib/Cache/CacheClient.cs` → Test: `SharedLibTest/Cache/CacheClientTests.cs`
- Source: `src/mypackage/handler.py` → Test: `tests/test_handler.py`

**Some test projects use subdirectories like `Unit/` for unit tests and keep integration tests at the root.** Check existing layout and match it.

Classify each source file as:
- **Has existing tests** → extend them
- **No tests yet** → create new test file in correct test project

### 5. Read Source Files and Existing Tests

For each source file:
1. Read the full source file — understand public API, methods, branches, edge cases
2. If an existing test file exists, read it — understand patterns and current coverage
3. Note the conventions used in the specific test project

#### .NET Test Conventions to Detect and Follow

Read 2-3 existing test files in the same test project and replicate:

- **Class naming**: typically `[Component]Tests`
- **Method naming**: typically `[Method]_[Condition]_[ExpectedResult]`
- **Attributes**: `[Fact]` for single tests, `[Theory]` with `[InlineData]` for parameterized
- **Traits**: `[Trait("Category", "...")]` matching test project
- **Base class**: some test projects use a shared base class — inherit from it if present
- **Constructor**: check if tests take `ITestOutputHelper` or fixture objects
- **Assertions**: check if project uses FluentAssertions, native xUnit Assert, or both
- **Mocking**: check if Moq is used, or custom mock classes in `Mocks/` directory
- **Async**: check if tests use `async Task` pattern
- **Collection fixtures**: check for `[Collection("...")]` attribute usage

#### Python Test Conventions to Detect and Follow

- **Class naming**: `Test[Component]`
- **Method naming**: `test_[method]_[condition]_[expected]`
- **Setup**: `setup_method()` for per-test setup
- **Mocking**: `unittest.mock` (Mock, patch, MagicMock)
- **Async**: `pytest.mark.asyncio` for async tests
- **Docstrings**: test methods should have docstrings if existing tests do

### 6. Write Tests (Iteration Loop)

Repeat until coverage target is met or max iterations reached.

#### 6a. Write or Extend Test Files

**If creating a new test file:**
- Create in the **correct test project** (step 4)
- Include all necessary `using` / imports
- Create test class following detected conventions (step 5)
- Write tests covering:
  - Happy path for each public method
  - Edge cases (null, empty, boundary values)
  - Error paths (exceptions, validation failures)
  - Branching logic (if/else, switch)

**If extending an existing test file:**
- Add new test methods for uncovered paths
- Do NOT modify or remove existing tests
- Match the style of existing tests in that file

**Test quality guidelines:**
- One behavior per test
- Descriptive method names explaining the scenario
- Arrange/Act/Assert pattern
- Mock external dependencies (DB, HTTP, cache, file system)
- Reuse existing mock classes from the test project's `Mocks/` directory
- Create new mock classes in `Mocks/` if needed (follow existing patterns)
- Do NOT write trivial tests (testing getters/setters with no logic)
- Do NOT test private methods directly — test through public API

#### 6b. Run Tests

Verify all tests pass:

**.NET:**
```bash
dotnet test <test-project.csproj> --verbosity normal 2>nul
```

**Python:**
```bash
pytest <test-directory> -v 2>nul
```

If any new tests FAIL:
1. Read the failure output
2. Fix the test code — **never modify source files**
3. Re-run until all tests pass
4. Only proceed to coverage once all tests are green

#### 6c. Run Coverage

**.NET (coverlet):**
```bash
dotnet test <test-project.csproj> /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura /p:CoverletOutput=./coverage/ --verbosity quiet 2>nul
```

If coverlet is not available, try `dotnet-coverage`:
```bash
dotnet-coverage collect "dotnet test <test-project.csproj> --no-build" -f cobertura -o coverage.xml 2>nul
```

**Python (pytest-cov):**
```bash
pytest <test-directory> --cov=<source-dir> --cov-report=term-missing -q 2>nul
```

**JS/TS (jest):**
```bash
npx jest --coverage --collectCoverageFrom='<source-glob>' 2>nul
```

Parse output for per-file line coverage percentages.

#### 6d. Evaluate Coverage

- If **all changed files >= target** → exit loop, go to step 7
- If **any file < target** → identify uncovered lines, go back to 6a
- **Maximum 3 iterations** — stop and report after 3 rounds regardless

On each iteration, focus ONLY on files still below target. Use the coverage report to identify specific uncovered lines, then write targeted tests for those exact paths.

### 7. Final Report

```
## Test Coverage Report

- **Scope**: git diff master (default)
- **Target**: 80%
- **Iterations**: 2
- **Status**: Target met (or: Reached 72% after 3 iterations)

### Per-File Coverage

| File | Before | After | Status |
|------|--------|-------|--------|
| Services/OrderService.cs | 0% | 85% | Met |
| Cache/CacheClient.cs | 45% | 82% | Met |
| Services/PaymentService.cs | 60% | 75% | Below target |

### Tests Written

- **New test files**: 2
  - MyAppTest/Services/OrderServiceTests.cs (12 methods)
  - SharedLibTest/Cache/CacheClientTests.cs (8 methods)
- **Extended test files**: 1
  - MyAppTest/Services/PaymentServiceTests.cs (+5 methods)
- **Total new test methods**: 25

### Uncovered Areas (if target not met)

- Services/PaymentService.cs:45-52 — Requires integration test with external API
- Services/PaymentService.cs:78-90 — Complex state setup needed for edge case
```

## Important Rules

1. **Test files go in test projects** — NEVER alongside source files. Follow the project mapping in step 4.
2. **Never modify source files** — only write/edit test files and mock classes
3. **Never delete existing tests** — only add new ones
4. **Follow project conventions exactly** — detect patterns from existing tests and replicate them
5. **Fix failing tests before checking coverage** — green tests first, coverage second
6. **Stop after 3 iterations** — report progress even if target isn't fully met
7. **Scope coverage to changed files** — don't try to cover the entire codebase
8. **Test behavior, not implementation** — write meaningful tests, not line-coverage padding
9. **Reuse existing mocks** — check the test project's `Mocks/` directory before creating new ones
10. **Ask before creating infrastructure** — if a test project or coverage tool doesn't exist, ask the user first

## Notes

- If the project has no test project for a source project, ask the user before creating one
- If coverage tooling is not installed, ask the user before adding packages
- For .NET, `dotnet build` may be needed before running tests
- Use `2>nul 2>/dev/null` to suppress stderr on both Windows and Unix
- When creating mock classes, place them in the test project's `Mocks/` directory
- For integration tests that need a test host, inherit from the project's existing test base class
