# code-project-1
code project college
#include <stdio.h>

#define N 9

// Function to print Sudoku grid
void printGrid(int grid[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            printf("%d ", grid[i][j]);
        }
        printf("\n");
    }
}

// Check if placing num is valid
int isSafe(int grid[N][N], int row, int col, int num) {

    // Check row
    for (int x = 0; x < N; x++)
        if (grid[row][x] == num)
            return 0;

    // Check column
    for (int x = 0; x < N; x++)
        if (grid[x][col] == num)
            return 0;

    // Check 3x3 subgrid
    int startRow = row - row % 3;
    int startCol = col - col % 3;

    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            if (grid[i + startRow][j + startCol] == num)
                return 0;

    return 1;
}

// Solve Sudoku using Backtracking
int solveSudoku(int grid[N][N]) {
    int row, col, found = 0;

    // Find empty cell
    for (row = 0; row < N; row++) {
        for (col = 0; col < N; col++) {
            if (grid[row][col] == 0) {
                found = 1;
                break;
            }
        }
        if (found) break;
    }

    // If no empty cell, puzzle solved
    if (!found)
        return 1;

    // Try numbers 1 to 9
    for (int num = 1; num <= 9; num++) {
        if (isSafe(grid, row, col, num)) {
            grid[row][col] = num;

            if (solveSudoku(grid))
                return 1;

            // Backtrack
            grid[row][col] = 0;
        }
    }

    return 0; // No solution
}

int main() {
    int grid[N][N];

    printf("Enter Sudoku (use 0 for empty cells):\n");

    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            scanf("%d", &grid[i][j]);

    printf("\nOriginal Sudoku:\n");
    printGrid(grid);

    if (solveSudoku(grid)) {
        printf("\nSolved Sudoku:\n");
        printGrid(grid);
    } else {
        printf("\nNo solution exists.\n");
    }

    return 0;
}
