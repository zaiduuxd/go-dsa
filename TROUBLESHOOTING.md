# Troubleshooting

Use this guide when a package in go-dsa does not build, a test fails, or an algorithm gives an unexpected result. The repository is organised by topic, so start by narrowing the problem to one package and, if possible, one test.

## Record your setup first

Note your Go version, operating system, the go-dsa commit you are using, and the exact command you ran. Check `go.mod` for the Go version the module expects.

## A package does not build

1. Run the build or test command from the repository root so that module paths resolve as intended.
2. Read the first compiler error. Later errors often follow from an earlier undefined name or type mismatch.
3. Confirm that the file is in the package folder you intended and that its package declaration matches the other files in that folder.
4. If imports fail, check whether the import path matches the module name in `go.mod` and the topic folder name.

## A test fails

- Run only the failing package first, then only the failing test if the test name is known.
- Compare the expected and actual values in the failure message. For slices, maps, trees, and linked lists, print or inspect the full structure rather than only its length.
- Check edge cases separately: empty input, one element, duplicate values, already sorted input, and reverse sorted input.
- If the test passes alone but fails with the full suite, look for shared state between tests or a result that depends on map iteration order.
- If a test sometimes passes and sometimes fails, record how often it fails and whether the input is generated randomly.

## An algorithm result looks wrong

- Write the smallest input that shows the problem and trace it by hand.
- Check whether the implementation changes its input. A mutated slice or shared node can make a second call behave differently from the first.
- Compare the result with the complexity notes in `complexity.md` when the problem is performance rather than correctness.
- For graph and tree problems, confirm the shape of your test data before changing the algorithm. A missing edge or a different root can explain a surprising traversal order.

## Reporting a problem

Open an issue with the package name, the smallest failing input or test, the command you ran, the expected result, the actual result, and your Go version. If you are proposing a fix, follow `CONTRIBUTING.md` and `STYLE.md`.
