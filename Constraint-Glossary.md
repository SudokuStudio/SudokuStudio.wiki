# Global constraints:
* Antiknight; digits a chess knight's move apart may not repeat
* Antiking; digits a chess king's move apart may not repeat
* Diagonals; digits along the marked diagonal(s) may not repeat
* Disjoint Groups; digits in the same relative position to their box may not repeat
* Nonconsecutive; [edge | corner] adjacent digits may not be consecutive
* Self Taxicab; digits _n_ cells apart, by edge adjacency only, may not repeat, where _n_ is the digit in the cell
* Taxicab; digits _n_ cells apart, by edge adjacency only, may not repeat, where _n_ is a preset number
# Local constraints:
* Arrow; digits along arrows must sum to the digit in the circle; digits may repeat
* Between; digits on between lines must be greater than one circle and less than the other; digits may repeat on the line but not the circles
** if no cells exist on the line then one endpoint is still greater than the other
* Clone; digits in cloned sets must be the same and in the same order
* Difference; cells separated by a white dot must differ by 1, or the number given (see Ratio)
* Even; cells with a gray square must be even (see Odd)
* Given; normal sudoku rules apply
* Killer; digits in cages must sum to the given cage total; digits may not repeat
* Little killer; digits along a diagonal must sum to the given total; digits may repeat
* Max; contiguous groups of cells with greater-than signs must be greater than all of their edge neighbors
* Min; contiguous groups of cells with less-than signs must be lesser than all of their edge neighbors
* Odd; cells with a gray circle must be odd (see Even)
* Palindrome; digits along palindromes must read the same from both ends
* Quadruple; digits in quadruple circles must appear at least once in the 1–4 neighboring cells
* Ratio; cells separated by a black dot must have a ratio of 2, or the number given (see Difference)
* Renban; digits along renban lines must be in a consecutive set in any order; digits may not repeat
* Sandwich; sandwich clues outside the grid indicate the sum of the digits between the 1 and the 9 in the indicated row or column
* Skyscraper; skyscraper clues outside the grid indicate the number of digits greater than all previous digits in that direction
* Slow Thermo; digits on slow thermos increase or stay the same from bulb to tip; digits may repeat (see Thermo)
* Thermo; digits on thermos increase from bulb to tip and may not repeat (see Slow Thermo)
* Whisper; adjacent digits along whispers must differ by at least 5; digits may repeat
* XV; cells separated by a roman numeral must sum to that number
* X-Sum; the first _x_ digits (including the first cell) must sum to the number clued outside of the grid, where _x_ is the first cell in the row or column


