# run a v1qs question through the Pi coding agent and return its answer

run a v1qs question through the Pi coding agent and return its answer

## Usage

``` r
cbb_run_question(
  question_id,
  model,
  base_dir = tempdir(),
  timeout_minutes = 60,
  process_timeout_seconds = timeout_minutes * 60 + 60,
  overwrite = FALSE,
  bfc = NULL,
  pi_path = "pi",
  trace_file = NULL
)
```

## Arguments

- question_id:

  character(1) value matched against \`v1qs\$question_id\`

- model:

  character(1) model string as configured in Pi's
  \`~/.pi/agent/models.json\`, e.g. \`"ollama/gpt-oss:20b"\` or
  \`"llama-cpp/qwen3.6-35b-a3b"\`

- base_dir:

  path under which the question folder is created, passed to
  \`cbb_setup_workspace()\`, default \`tempdir()\`

- timeout_minutes:

  numeric(1) time budget stated in the prompt and used to derive the
  default process timeout, default 60

- process_timeout_seconds:

  numeric(1) hard wall-clock limit for the \`pi\` process itself,
  default \`timeout_minutes \* 60 + 60\`

- overwrite:

  logical(1); if TRUE, remove and recreate an existing question folder,
  default FALSE

- bfc:

  a \`BiocFileCache\` instance; if NULL, \`cbb_filecache()\` is used

- pi_path:

  character(1) path to the \`pi\` executable, default \`"pi"\` (resolved
  via \`PATH\`)

- trace_file:

  character(1) path to additionally stream raw JSONL output to as it is
  produced (e.g. for \`tail -f\` while the run is in progress); if NULL
  (default), no such file is written. Unlike \`raw_stdout\` in the
  return value, this file is populated incrementally during the run, not
  only after \`pi\` exits

## Value

a list with elements \`question_id\`, \`model\`, \`answer\`, \`usage\`
(token counts and cost, see Note), \`elapsed_secs\`, \`raw_stdout\`
(character vector of JSONL lines), \`raw_stderr\`, and \`workspace\` (as
returned by \`cbb_setup_workspace()\`)

## Note

mirrors \`PiProvider\` (\`run_benchmark.py\`) added on the
\`pi-qwen-adaptation\` branch of
\[vjcitn/compbiobench-runner\](https://github.com/vjcitn/compbiobench-runner)
(since merged to \`main\`) to support the Pi coding agent as a harness
for locally-served models such as Ollama's \`gpt-oss:20b\` and a
llama.cpp-served Qwen3.6-35B-A3B – this provider is not present in
Genentech's upstream \`compbiobench-runner\`. \`cbb_run_question()\`
invokes \`pi –mode json –model \<model\> –no-session –print \<prompt\>\`
with the working directory set to the staged \`workspace/\` folder (Pi
has no \`–add-dir\` equivalent; filesystem/tool scope is just the
process's cwd), then sums usage across every assistant \`message_end\`
event and takes the last one's last non-empty line as the answer.
Locally-served models (Ollama, llama.cpp's \`llama-server\`, etc.) have
no catalog price, so \`usage\$cost_usd\` is always 0 here – only token
counts are meaningful.

## Examples

``` r
if (FALSE) { # \dontrun{
  res = cbb_run_question("variant-coordinate-lookup-1-q2821",
                          model = "llama-cpp/qwen3.6-35b-a3b")
  res$answer
  res$usage

  # watch the trace live from another terminal with e.g.
  # tail -f /tmp/q2821_trace.jsonl
  res = cbb_run_question("variant-coordinate-lookup-1-q2821",
                          model = "llama-cpp/qwen3.6-35b-a3b",
                          trace_file = "/tmp/q2821_trace.jsonl")
} # }
```
