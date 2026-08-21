# Senior Digit Lab

A client-side calculator for the Senior Odd and Senior Even 3-row digit sequences.

## Usage

Paste three-digit values copied from Excel into the input box. Newlines, tabs, commas, semicolons, and spaces are accepted. Press **Calculate Senior tables**.

For each 3-row group, the selected path is:

- first row: tens digit;
- second row: hundreds digit;
- third row: hundreds digit.

The three selected digits are added and only the unit digit is retained. Odd groups begin at rows **1, 7, 13, …**; Even groups begin at rows **4, 10, 16, …**. A result is shown when at least two groups continue with the same result. Group colors loop for additional groups.

The application is static and runs entirely in the browser; no pasted data is uploaded.
