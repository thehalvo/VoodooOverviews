# Paper Circuit

Design a browser puzzle maker for teachers who run a weekly logic club. A teacher lays out a path of colored tiles, hides some of them and prints a worksheet. Students must be able to solve every published puzzle from the visible clues alone. The editor should explain when there are two valid answers.

## Rules on the page

Use a rectangular grid from three by three through seven by seven. Each cell holds a circle, triangle or square. Equal shapes may never touch horizontally or vertically. Every row and column has a printed count for each shape. Some cells are fixed clues. A solution must fill every cell, satisfy all counts and leave the clues unchanged.

Use both shape and color. A black and white photocopy must preserve every rule. Include the grid dimensions, rules, teacher title and an optional student name line on the worksheet. The solution belongs on a separate page with a conspicuous Answer key heading.

## Authoring flow

Start with a valid three by three example and a blank puzzle option. The teacher fills a solution using a shape palette or keys 1 through 3. Show conflicting neighbors immediately and calculate counts from the completed solution. Save an unfinished draft at any time. Allow clue hiding only when the full board is valid.

In clue mode, selecting a tile toggles its visibility without erasing the solution. A side panel shows Checking, Unique, Multiple answers or Unverified. If there are two answers, highlight the first cell where they differ and let the teacher reveal its correct shape. Support undo and redo for every edit. Restoring a clue is one step.

## Verification engine

Build with TypeScript, semantic HTML and a dedicated web worker. Track remaining counts per row and column. Reject any assignment that would make a remaining count negative or larger than the remaining possible positions. Choose the unfilled cell with the fewest legal shapes, breaking ties in reading order. Try shapes in a fixed order. Stop after two complete solutions. Only report Unique after exhausting all alternatives.

Attach a monotonically increasing edit revision to every check. Ignore stale replies. Cancel the previous worker on a new edit. After five seconds report Unverified and allow a longer explicit check. A timeout is never a proof. Enable worksheet export only for the current verified revision with a solution identical to the teacher's board.

## Persistence and printing

Store drafts locally in IndexedDB with a format version, dimensions, title, solution and clue mask. Export and import a portable JSON file. Validate bounds and values before replacing a draft. Discard any imported verification claim and run the solver again. Render print pages locally for US Letter and A4. Keep browser editing controls out of print and avoid splitting a grid across pages.

## How I will judge it

- Verify the fully revealed example, then hide all tiles on a cyclic three by three board with one of each shape per line. Show at least two answers.
- Compare the solver to an independent exhaustive enumeration on small grids.
- Edit while a long check is pending. An earlier Unique result cannot enable printing.
- Print a seven by seven puzzle in grayscale and solve it using only the worksheet.

Keep accounts, remote sharing, paid puzzle packs and automated difficulty scores out of version one.
