# parse one line of Pi's \`–mode json\` JSONL stream, tolerating non-JSON lines

parse one line of Pi's \`–mode json\` JSONL stream, tolerating non-JSON
lines

## Usage

``` r
.cbb_parse_jsonl_line(line)
```

## Arguments

- line:

  character(1) single line of output

## Value

a list (from \`jsonlite::fromJSON(..., simplifyVector = FALSE)\`), or
\`list(type = "raw", content = line)\` if \`line\` is not valid JSON
