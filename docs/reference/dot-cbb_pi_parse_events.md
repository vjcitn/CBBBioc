# sum Pi per-turn usage fields and extract the final answer from a \`pi –mode json\` run

sum Pi per-turn usage fields and extract the final answer from a \`pi
–mode json\` run

## Usage

``` r
.cbb_pi_parse_events(raw_lines)
```

## Arguments

- raw_lines:

  character vector, one JSONL event per element (Pi's stdout)

## Value

a list with elements \`answer\` (character(1)) and \`usage\` (list of
\`input_tokens\`, \`output_tokens\`, \`cache_read_tokens\`,
\`cache_creation_tokens\`, \`cost_usd\`)

## Note

Pi attaches a \`usage\` object to every assistant \`message_end\` event,
but it reports only that one streamed turn's usage, not the session's
cumulative usage – so, as in \`PiProvider.parse_output()\` from the
\`pi-qwen-adaptation\` branch of
\[vjcitn/compbiobench-runner\](https://github.com/vjcitn/compbiobench-runner)
(merged to \`main\`; \`PiProvider\` is not present in Genentech's
upstream \`compbiobench-runner\`), token counts here are summed across
every assistant \`message_end\` event, and the answer is taken from the
last one's last non-empty text line
