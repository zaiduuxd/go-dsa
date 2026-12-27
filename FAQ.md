# Frequently asked questions

This FAQ is for learners and contributors using Go Data Structures and Algorithms, a hands on resource for learning and rehearsing data structures and algorithms in Go.

## How is the repository organised?

Topics live in directories such as `array`, `strings`, `tree`, `graph`, `dp` and `backtracking`. Each topic directory has a README with implementation notes, complexity analysis, applications and rehearsal problems.

## How do I run the tests for one topic?

Run the Go tests for that package from the repository root, for example `go test ./array/...`. Use `go test ./...` when you need the full suite.

## Which Go version should I use?

Use the Go version declared in `go.mod`. If your local toolchain is older, upgrade Go before reporting a build failure.

## Can I use this project for interview practice?

Yes. Start with the preface and complexity notes, then work through rehearsal problems by topic. Try each problem before reading the implementation.

## How do I get support or report a mistake?

Search existing issues first. Include the topic, file name, input, expected output, actual output and your Go version. For a documentation mistake, link to the exact section and quote the sentence that needs correction.

## Troubleshooting

### Tests fail on a clean checkout

Confirm your Go version matches `go.mod`, run `go mod download`, and rerun the single failing package with `go test -run TestName ./package/...` to isolate the failure.

### A package is not found

Run commands from the repository root and check the directory spelling. Package paths use the topic directory names shown in the repository.

### My solution passes locally but fails in review

Check edge cases such as empty input, duplicate values, negative numbers and large inputs. Also run the formatter and any lint checks described in `CONTRIBUTING.md`.

### A complexity claim looks wrong

State the input size you assumed, the operation you counted, and a small example that shows the difference. Complexity notes are easier to review with a concrete case.

### Links in a topic README do not work

Report the source file, the link text and the target you expected. Relative links should point to files inside the same topic directory unless the README says otherwise.
