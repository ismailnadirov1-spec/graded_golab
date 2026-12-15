# AI Assistance Log — Go Concurrent Chunk Sorting (`gosort.go`)

- **Tool used:** Google Antigravity (Gemini)
- **Date:** December 13–15, 2026
- **How AI was used:** Explaining lab requirements, outlining function structures/skeletons, and debugging user-written Go code (syntax errors, off-by-one bugs, slice aliasing, goroutine synchronization, and compiler errors). All final code in `gosort.go` was written and edited by the student.

---

## Summary of Prompts & Debugging by Function

### 0. Setup & Requirements Review
- **Student prompt:** Shared the "Concurrent Chunk Sorting in Go" assignment requirements and `gosort_starter.zip`.
- **AI response:** Reviewed the starter files and highlighted key constraints (student constants/header comments, no `"sort"` or `"slices"` imports, copying slices before in-place sorting, `gofmt`, and citation requirements).

---

### 1. `ChunkCount(n int) int` (Grade 4)
- **Student prompt:** *"why are there errors in my code? check it"* (screenshot of initial `ChunkCount`).
- **AI debugging feedback:**
  - `k = 0` caused `undefined: k` because Go requires `k := 0` for initial declaration.
  - `for k*k <= n` caused an off-by-one error on perfect squares (e.g., `n = 16` returned `5` instead of `4`); needed `k*k < n`.
  - `if k < 4 { return 3 }` violated the minimum of `4` chunks (`return 4`).
- **Student prompt:** Updated `k := 0` and `return 4` and asked *"What about now?"*
- **AI debugging feedback:** Pointed out that `for k*k <= n` still needed to be changed to `for k*k < n`.

---

### 2. `SplitChunks(nums []int, k int) [][]int` (Grade 5)
- **Student prompt:** *"Can you give the structure of the next function of the code?"*
- **AI guidance:** Explained using `base := n / k`, `rem := n % k`, assigning `base + 1` elements to chunks with `i < rem`, and advancing a `start` index across `nums`.
- **Student prompt:** Shared draft implementation and asked *"check it"*.
- **AI debugging feedback:**
  - `size := baseif i <= extra` was missing a newline between `base` and `if`.
  - `i <= extra` was an off-by-one error (should be `i < extra`).
  - `chunks append(...)` was missing `=` and appended onto a slice already initialized with `make([][]int, k)` (doubling its length).
  - `start` was never updated (`start = end` missing).
- **Student prompt:** Shared revised code with `make([][]int, 0, k)` and `start = end`, asking *"Now?"*
- **AI debugging feedback:** Noted that `if i <= extra` still needed to be `if i < extra`.

---

### 3. `MergeTwo(a, b []int) []int` (Grade 6)
- **Student prompt:** *"give me the structure of the next function"*
- **AI guidance:** Outlined allocating `make([]int, 0, len(a)+len(b))`, advancing two indexes `i` and `j`, and appending remaining elements from `a[i:]` and `b[j:]`.
- **Student prompt:** Shared draft implementation and asked *"Here, check"*.
- **AI debugging feedback:**
  - Missing closing `}` at the end of the function.
  - Incremented `i++` instead of `j++` inside the `else` branch.
  - `result = append(result, b[j])` risked an out-of-bounds panic, dropped remaining elements in `b`, and ignored leftovers in `a`; replaced with `a[i:]...` and `b[j:]...`.
- **Student prompt:** Shared corrected `MergeTwo`.
- **AI confirmation:** Verified syntax, logic, edge cases, and non-mutation of inputs.

---

### 4. `MergeAll(chunks [][]int) []int` (Grade 7)
- **Student prompt:** *"whats the next function's structure?"*
- **AI guidance:** Explained iteratively merging chunks with `MergeTwo` (and noted pairwise merging as an optional optimization for large inputs).
- **Student prompt:** Shared a pairwise-merge implementation and asked *"Would this work?"*
- **AI debugging feedback:**
  - Missing `if len(chunks) == 0` check, which caused an index-out-of-range panic on `current[0]` when `chunks` was empty.
  - Inner loop `i+1 < len(current)` dropped the last unpaired chunk whenever `len(current)` was odd; suggested carrying over `current[len(current)-1]` when `len(current)%2 == 1`.
- **Student prompt:** Shared updated `MergeAll` and asked *"debug this"*.
- **AI debugging feedback:** Logic was correct; only missing the closing `}` at the end of the function.

---

### 5. `SortChunks(chunks [][]int, sortFn func([]int))` (Grade 8)
- **Student prompt:** *"lets go on to SortChunks, gimme a skeleton of this code."*
- **AI guidance:** Provided a `sync.WaitGroup` skeleton showing `"sync"` import, `wg.Add(1)` before `go func(c []int)`, `defer wg.Done()`, and `wg.Wait()`.
- **Student prompt:** Shared draft implementation and asked *"Is this decent?"*
- **AI debugging feedback:**
  - Missing `go` keyword before `func(c []int)` caused sequential execution instead of concurrent goroutines.
  - `wg.Add(1)` was placed inside the function instead of before `go func(...)`, creating a race condition with `wg.Wait()`.
- **Student prompt:** Asked which commands run and check per-grade tests.
- **AI response:** Explained `go test -v -race .` and `go test -v -race -run TestG4 .` through `TestG10`.

---

### 6. `ConcurrentSort(nums []int) []int` (Grade 9)
- **Student prompt:** *"give me a guide of the next func. its a bit confusing tbh"*
- **AI guidance:** Explained copying `nums` via `make` + `copy` (to avoid mutating `nums` via shared sub-slice backing arrays) and chaining `ChunkCount`, `SplitChunks`, `SortChunks(chunks, SortChunk)`, and `MergeAll`.
- **Student prompt:** *"whats the problem here?"* (screenshot of `ConcurrentSort`).
- **AI debugging feedback:**
  - `SortChunk()` called the function instead of passing the function value `SortChunk`.
  - `data := nums` only copied the slice header instead of copying elements (`make` + `copy` required).
  - Leftover `return nil` below `return MergeAll(chunks)` caused an unreachable-code warning.

---

### 7. `ParseNumbers(text string) ([]int, error)` (Grade 10)
- **Student prompt:** *"whats the next step?"*
- **AI guidance:** Outlined importing `"fmt"`, `"strconv"`, and `"strings"`, splitting by `"\n"`, trimming whitespace with `strings.TrimSpace`, skipping empty lines, parsing with `strconv.Atoi`, and returning `fmt.Errorf("line %d: ...", i+1, ...)` on error.
- **Student prompt:** Shared partial `ParseNumbers` snippet.
- **AI debugging feedback:** `strings.TrimSpace(line)` discards its return value unless assigned back (`line = strings.TrimSpace(line)`).
- **Student prompt:** Shared completed `ParseNumbers` draft.
- **AI debugging feedback:** `if err == nil` was inverted (returning an error on valid integers instead of `err != nil`).
- **Student prompt:** *"there are still some errors? like the red underlines"* (screenshot showing red underlines on `strings`, `strconv`, and `fmt`).
- **AI debugging feedback:** Added `"fmt"`, `"strconv"`, and `"strings"` to the `import (...)` block at the top of `gosort.go`.

---

### 8. Submission & Citation Guidance
- **Student prompt:** Asked how to copy the GitHub commit URL for submission and whether AI citations are still required inside `gosort.go`.
- **AI response:** Explained running `gofmt -w gosort.go`, running `go test -v -race .`, pushing and copying the commit URL from GitHub, and ensuring line 2 + inline comments in `gosort.go` cite AI assistance (since only `gosort.go` is graded).
