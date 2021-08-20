## Graphics-specific

- Perspective correct interpolation should apply for UV, normal, and colors
- Clipping should execute before perspective division

## Language-Specific

- Self-referential functions and the design of options https://commandcenter.blogspot.com/2014/01/self-referential-functions-and-design.html
  + In this article, Rob Pike discusses an elegant way of designing options, which is perfectly fit for the vast of graphics-related algorithm and applications.
- Optimize `memset` idiom for loops, see https://golang.org/issue/5373
  + It is quite often to clear a chunk of memory. In Go, there is no such thing as `memset` in C. However, we can utilize for-range loop from a special compiler optimization.
  + Do:
  ```go
  for i := 0; i < len(buf); i++ { buf[i] = 0 }
  ```
- Bound check elimination, see https://golang.org/issue/27857, and https://go101.org/article/bounds-check-elimination.html
  + Accessing elements in a slice is quite often but sometimes it cannot have the level of performance compared to C. This is because of the Go's bound checks (for memory security reasons). In order to eliminate the bound checks, one may add additional checks before loop access.
  + Do: `go build -gcflags="-d=ssa/check_bce/debug=1"`
- Use concreate `At` and `Set`, such as `RGBAAt` and `SetRGBA` if an image is `RGBA` image. In this way, it can avoid memory allocation. See https://golang.org/issue/44808.
  + Do:
  ```diff
  - img.Set(x, y, color)
  + img.SetRGBA(x, y, color)
  ```