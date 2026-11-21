## Cover a survey that crosses a grid origin

Returns [first column, first row, last column, last row, tile count]. Both bounds are inclusive; coordinates must already use the same projected CRS. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `curlew-demo.blyx`.
2. Type `blyx-curlew-demo` and select **Curlew — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
-1
0
2
1
8
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-curlew)
