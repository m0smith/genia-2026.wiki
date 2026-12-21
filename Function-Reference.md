# Genia Function Reference

Alphabetical index of the 315 out-of-the-box prelude functions. Generated from source `@doc`/`@meta`; do not edit by hand.

| Function | Category | Summary |
| --- | --- | --- |
| [abs](abs) | math | Return the absolute value of a number. |
| [absence_context](absence_context) | option | Read the optional context metadata of a structured `none(...)` value. |
| [absence_meta](absence_meta) | option | Read the full metadata of a structured `none(...)` value as a map. |
| [absence_reason](absence_reason) | option | Read the reason label of a structured `none(...)` value. |
| [accumulate](accumulate) | Value templates | Validate a value against an inspectable Template, accumulating every independent path-aware diagnostic. |
| [actor](actor) | actor | Create an actor with initial state and a message handler. |
| [actor_alive?](actor_alive-p) | actor | Check whether an actor's worker thread is alive. |
| [actor_call](actor_call) | actor | Send a message and wait for a reply (synchronous request-reply). |
| [actor_error](actor_error) | actor | Return the actor error option. |
| [actor_failed?](actor_failed-p) | actor | Check whether an actor has failed. |
| [actor_restart](actor_restart) | actor | Restart a failed or stopped actor with a new initial state. |
| [actor_send](actor_send) | actor | Send a message to an actor for asynchronous processing. |
| [actor_state](actor_state) | actor | Read the current actor state without sending a message. |
| [actor_status](actor_status) | actor | Return the actor status string. |
| [actor_stop](actor_stop) | actor | Gracefully stop an actor after draining its mailbox. |
| [alternatives](alternatives) | Value templates | Construct a structural discriminated-alternative Template selecting one branch by an explicit string discriminator field. |
| [any?](any-p) | list | Return `true` when any element satisfies a predicate. |
| [append](append) | list | Concatenate zero or more lists. |
| [application_expr?](application_expr-p) | syntax | Check whether `expr` is a quoted application form `(app operator operand1 operand2 ...)`. |
| [apply](apply) | fn | Call `proc` with a list of positional arguments. |
| [apply_raw](apply_raw) | Function helpers | Call a function with a list of positional arguments without automatic absence propagation. |
| [argv](argv) | CLI | Return the trailing command-line arguments as a list of strings. |
| [as_seq](as_seq) | flow | Explicitly adapt a list or string into a Seq-compatible ordered source. |
| [assert_eq](assert_eq) | Testing | Assert that two values are equal. |
| [assert_true](assert_true) | Testing | Assert that a value is true. |
| [assignment_expr?](assignment_expr-p) | syntax | Check whether `expr` is an assignment form `(assign name value)`. |
| [assignment_name](assignment_name) | syntax | Return the assigned symbol from a quoted assignment expression. |
| [assignment_value](assignment_value) | syntax | Return the value expression from a quoted assignment expression. |
| [awk_count](awk_count) | awk | Count rows that satisfy an AWK-style predicate. |
| [awk_filter](awk_filter) | awk | Filter rows with an AWK-style predicate. |
| [awk_map](awk_map) | awk | Map rows with AWK-style line numbering. |
| [awkify](awkify) | awk | Apply an AWK-style row function over a list of rows. |
| [block_expr?](block_expr-p) | syntax | Check whether `expr` is a block form `(block ...)`. |
| [block_expressions](block_expressions) | syntax | Return the tail of a quoted block expression as a pair-chain sequence of subexpressions. |
| [branch_body](branch_body) | syntax | Return the quoted result/body expression of a match branch. |
| [branch_guard](branch_guard) | syntax | Return the quoted guard of a guarded match branch. |
| [branch_has_guard?](branch_has_guard-p) | syntax | Check whether a quoted match branch carries a guard expression. |
| [branch_pattern](branch_pattern) | syntax | Return the quoted pattern of a match branch. |
| [byte_length](byte_length) | string | Return the UTF-8 byte length of a string. |
| [car](car) | Pairs | Return the first value of a pair. |
| [cdr](cdr) | Pairs | Return the second value of a pair. |
| [cell](cell) | cell | Create a ready cell with initial state and no cached error. |
| [cell_alive?](cell_alive-p) | cell | Check whether the cell worker thread is alive. |
| [cell_error](cell_error) | cell | Return `none` when the cell is ready, or `some(error)` when failed. |
| [cell_failed?](cell_failed-p) | cell | Check whether a cell is currently failed. |
| [cell_get](cell_get) | cell | Read the current cell state. |
| [cell_send](cell_send) | cell | Queue an asynchronous state update function for a cell. |
| [cell_state](cell_state) | cell | Alias for `cell_get`. |
| [cell_status](cell_status) | cell | Return `"ready"` or `"failed"`. |
| [cell_stop](cell_stop) | cell | Gracefully stop a cell after draining its mailbox. |
| [cell_with_state](cell_with_state) | cell | Create a ready cell backed by the provided ref. |
| [chunk](chunk) | Retrieval | Construct exact ordered chunks from a validated document and chunker callback. |
| [clear_screen](clear_screen) | io | Clear the terminal screen and move the cursor to the top-left corner. |
| [cli_flag?](cli_flag-p) | cli | Check whether parsed options contain a truthy flag value. |
| [cli_option](cli_option) | cli | Return a parsed option value when present. |
| [cli_option_or](cli_option_or) | cli | Return a parsed option value or `default` when the option is missing. |
| [cli_parse](cli_parse) | cli | Parse raw CLI args into `[opts, positionals]`, optionally using a minimal `flags` / `options` / `aliases` spec map. |
| [collect](collect) | flow | Return list data from a list or by materializing a Flow. |
| [collect_sheet](collect_sheet) | Sheets | Collect homogeneous map records into an immutable Sheet. |
| [collect_validated](collect_validated) | Validation | Collect Outcome values into clean values and diagnostics. |
| [column](column) | Sheets | Extract exact Sheet cells into a fresh List in row order using canonical name identity. Reject missing names. |
| [columns](columns) | Sheets | Return a Sheet's column names in deterministic order. |
| [compose](compose) | fn | Compose functions right-to-left into one callable. |
| [concat](concat) | string | Concatenate two strings. |
| [config_args](config_args) | Configuration | Normalize explicit program arguments into an R10 values-source descriptor. |
| [config_get](config_get) | Configuration | Read and validate one configuration value through a provider. |
| [config_get_or](config_get_or) | Configuration | Read and validate one configuration value or use an explicit default. |
| [config_provider](config_provider) | Configuration | Construct an ordinary configuration provider from an explicit source. |
| [config_standard](config_standard) | Configuration | Construct the conventional ordered configuration provider snapshot. |
| [config_view](config_view) | Configuration | Construct a qualified configuration lookup callable over an explicit provider. |
| [cons](cons) | Pairs | Construct a pair from two values. |
| [contains](contains) | string | Check whether `needle` occurs inside `haystack`. |
| [count](count) | list | Count elements in a list. |
| [datastore_capabilities](datastore_capabilities) | Lifecycle | Report the capabilities of a live DataStore handle. |
| [datastore_get](datastore_get) | Lifecycle | Look up one key on a live DataStore handle. |
| [datastore_peer](datastore_peer) | Lifecycle | Build a lifecycle peer from an explicit host binding, configuration and authority. |
| [datastore_read](datastore_read) | Lifecycle | Read a request lazily as a Flow of Option items. |
| [datastore_read_sheet](datastore_read_sheet) | Lifecycle | Read a whole read-only result into a Sheet, eagerly. |
| [datastore_request](datastore_request) | Lifecycle | Build an opaque, provider-dialect request. |
| [datastore_submit](datastore_submit) | Lifecycle | Submit one provider-dialect change set; protected values are rejected, so store a reference or hash instead. |
| [datastore_transaction_peer](datastore_transaction_peer) | Lifecycle | Wrap a scope's work in one transaction on a named DataStore: commit when the scope succeeds, roll back when it fails. |
| [debug_repr](debug_repr) | I/O | Return the deterministic debug representation of a value. |
| [dec](dec) | math | Decrement a number by one. |
| [declassify](declassify) | Configuration | Declassify a protected value with matching explicit authority. |
| [default_field](default_field) | Value templates | Wrap a field Template with an explicit missing-only default. |
| [define](define) | eval | Define a name in the current metacircular environment frame. |
| [derive](derive) | Sheets | Return a Sheet with one derived column. |
| [diagnostic_error](diagnostic_error) | validation | Create a field/index-aware error diagnostic map. |
| [diagnostic_field](diagnostic_field) | validation | Return a diagnostic map's field. |
| [diagnostic_reason](diagnostic_reason) | validation | Return a diagnostic map's reason. |
| [diagnostic_skipped](diagnostic_skipped) | validation | Create a field/index-aware skipped diagnostic map. |
| [display](display) | I/O | Return the display representation of a value. |
| [doc](doc) | Documentation | Return the canonical documentation string for a bound name. |
| [drop](drop) | list | Drop the first `n` items from a list. |
| [each](each) | flow | Run `fn` for each item of a list or Flow, passing the original items through. |
| [embed](embed) | Retrieval | Construct an embedding callable through an explicit provider boundary. |
| [empty?](empty-p) | list | Check whether a list has no elements. |
| [empty_env](empty_env) | eval | Create a fresh metacircular evaluation environment. |
| [ends_with](ends_with) | string | Check whether a string ends with a suffix. |
| [entry_bytes](entry_bytes) | File / zip | Return the bytes stored in a zip entry. |
| [entry_json](entry_json) | File / zip | Return whether a zip entry name has a JSON suffix. |
| [entry_name](entry_name) | File / zip | Return a zip entry's filename. |
| [err](err) | option | Construct a recoverable Outcome failure value `err(reason)`. |
| [eval](eval) | eval | Evaluate a quoted Genia expression in a metacircular environment. |
| [evolve](evolve) | flow | Create a Flow by repeatedly applying `step` to the previous value. |
| [exact](exact) | Numeric | Convert a finite Float64 to the exact Decimal it represents, or return an already-exact Integer/Decimal/Rational unchanged. |
| [exact_shape](exact_shape) | Value templates | Construct an inspectable exact-shape Template from a field Templates map. |
| [exact_shape_match](exact_shape_match) | Value templates | Match a value against an exact shape template. |
| [extend](extend) | eval | Create a child metacircular environment with lambda parameters bound to argument values. |
| [fields](fields) | awk | Split a row into whitespace-separated fields, keeping the original row first. |
| [filter](filter) | list | Keep elements where `predicate(x)` is `true`. |
| [find](find) | string | Find the first index of `needle` within `value`. |
| [find_opt](find_opt) | list | Canonical maybe-returning predicate-search helper for lists. |
| [first](first) | list | Return the first element as structured absence-aware Option. |
| [first_opt](first_opt) | list | Compatibility alias for `first(list)`. |
| [flat_map_some](flat_map_some) | option | Apply the Option-returning function `f` to the inner value of `some(value)`. |
| [float64](float64) | Numeric | Construct an explicit IEEE-754 binary64 Float64 from an exact numeric value, or return an existing Float64 unchanged. |
| [flush](flush) | io | Flush an output sink. |
| [force](force) | Evaluation | Force a delayed promise and return its value. |
| [format](format) | string | Render `template` by substituting placeholders from `values`. |
| [Format](Format-host) | Value templates | Construct a tagged representation template. |
| [format_compose](format_compose) | string | Compose string templates and Format values into one reusable Format. |
| [format_tag](format_tag) | Value templates | Return the tag of a representation template. |
| [format_template](format_template) | Value templates | Return the inner template of a representation template. |
| [get](get) | option | Look up `key` in a map target, returning an absence-aware Option. |
| [get?](get-p) | option | Compatibility alias for `get(key, target)`. |
| [head](head) | list | Convenience alias for `take`. |
| [help](help) | Documentation | Show the public help overview or documentation for one bound name. |
| [http_operation](http_operation) | HTTP | Construct one inert, closed HTTP operation value with no network IO. |
| [inc](inc) | math | Increment a number by one. |
| [index](index) | Retrieval | Construct an opaque retrieval index through an explicit provider boundary. |
| [inner_join](inner_join) | Sheets | Join matching Sheet keys in left-then-right row order, retaining duplicate matches and the left key. The pinned C++ host supports this under `sheet_relational`. |
| [input](input) | I/O | Read one line from standard input. |
| [inspect](inspect) | fn | Log `value` for debugging and return it unchanged. |
| [is_empty](is_empty) | string | Check whether a string is empty. |
| [is_none?](is_none-p) | option | Alias for `none?(opt)`. |
| [is_some?](is_some-p) | option | Alias for `some?(opt)`. |
| [join](join) | string | Join the strings in `xs` with `sep` between elements. |
| [json_decode](json_decode) | json | Decode JSON text or UTF-8 bytes through the portable JSON representation boundary. |
| [json_encode](json_encode) | json | Encode a supported ordinary or `json`-represented value as deterministic JSON. |
| [json_parse](json_parse) | json | Parse JSON text into Genia runtime data. |
| [json_pretty](json_pretty) | json | Compatibility alias for `json_stringify`. |
| [json_schema](json_schema) | json | Compile the supported JSON Schema structural subset into a Template. |
| [json_stringify](json_stringify) | json | Render a Genia value as deterministic pretty JSON. |
| [keep_some](keep_some) | flow | Keep only successful Option values from a flow. |
| [keep_some_else](keep_some_else) | flow | Apply an Option-returning `stage` to each flow item, routing failures to `dead_handler`. |
| [lambda_body](lambda_body) | syntax | Return the quoted lambda body. |
| [lambda_expr?](lambda_expr-p) | syntax | Check whether `expr` is a lambda form. |
| [lambda_params](lambda_params) | syntax | Return the quoted lambda parameter structure. |
| [last](last) | list | Return the last element as an Option. |
| [length](length) | list | Count elements in a list. |
| [lifecycle_child](lifecycle_child) | Lifecycle | Run a child execution scope nested under an active parent scope handle. |
| [lifecycle_config](lifecycle_config) | Lifecycle | Bind an already-constructed configuration provider as a reserved, non-shadowable lifecycle peer. |
| [lifecycle_context](lifecycle_context) | Lifecycle | Read inward-only lifecycle context exposed by an entered peer or an ancestor scope. |
| [lifecycle_repeat](lifecycle_repeat) | Lifecycle | Run a fresh element execution scope for each consumed list or flow element, exposing reserved element/index context. |
| [lifecycle_require](lifecycle_require) | Lifecycle | Return a lifecycle result's value, or fail the enclosing scope and keep every inner failure. Accepts one result or a list of them. Call it directly: in a pipeline, an earlier none or err skips it. |
| [lifecycle_scope](lifecycle_scope) | Lifecycle | Run a fresh root execution scope through explicit peer definitions and one work callable. |
| [lines](lines) | flow | Create a Flow from `stdin`, an incoming Flow, or a list of strings. |
| [list](list) | list | Build a list from all provided arguments. |
| [log](log) | I/O | Write values to standard error with a trailing newline. |
| [lookup](lookup) | eval | Look up a symbol in a metacircular evaluation environment. |
| [lower](lower) | string | Convert a string to lowercase. |
| [map](map) | list | Apply a function to every list element. |
| [map2](map2) | Collections | Apply an ordinary callee pairwise to equal-length Lists in order. Raw calls pass exact elements and retain Outcome results. |
| [map_count](map_count) | map | Return the number of entries in a map. |
| [map_get](map_get) | map | Return the stored value for `key`, or `none("missing-key", {key: key})` when absent. |
| [map_has?](map_has-p) | map | Report whether a map contains `key`. |
| [map_item_key](map_item_key) | map | Return the key from a map item `[key, value]` pair. |
| [map_item_value](map_item_value) | map | Return the value from a map item `[key, value]` pair. |
| [map_items](map_items) | map | Return the entries of a map as a list of `[key, value]` pairs. |
| [map_keys](map_keys) | map | Return a list of all keys in a map. |
| [map_new](map_new) | map | Create an empty persistent map value. |
| [map_put](map_put) | map | Return a new map with `key` set to `value`. |
| [map_remove](map_remove) | map | Return a new map with `key` removed. |
| [map_some](map_some) | option | Apply `f` to the inner value of `some(value)`, returning `some(result)`. |
| [map_values](map_values) | map | Return a list of all values in a map. |
| [match_branches](match_branches) | syntax | Return the quoted branch sequence of a match expression. |
| [match_expr?](match_expr-p) | syntax | Check whether `expr` is a quoted pattern-match form `(match ...)`. |
| [max](max) | math | Return the larger of two numbers. |
| [merge](merge) | flow | Concatenate two flows into one output flow. |
| [meta](meta) | Documentation | Return the metadata map for a bound name. |
| [min](min) | math | Return the smaller of two numbers. |
| [mod](mod) | math | Return the remainder of `a / b`. |
| [model](model) | AI composition | Construct a model callable through an explicit provider boundary. |
| [move_cursor](move_cursor) | io | Move the terminal cursor to column `x`, row `y`. |
| [nil?](nil-p) | list | Check whether a value is `nil`. |
| [none?](none-p) | option | Check whether a value is any `none...` Option form. |
| [nth](nth) | list | Return the element at zero-based index `n` as structured absence-aware Option. |
| [nth_opt](nth_opt) | list | Compatibility alias for `nth(index, list)`. |
| [null?](null-p) | Pairs | Return whether a value is the empty pair-list terminator. |
| [open_shape](open_shape) | Value templates | Construct an inspectable open-shape Template from a field Templates map. |
| [open_shape_match](open_shape_match) | Value templates | Match a value against an open shape template. |
| [operands](operands) | syntax | Return the operand tail of a quoted application expression as a pair-chain sequence. |
| [operator](operator) | syntax | Return the operator/callee part of a quoted application expression. |
| [or_else](or_else) | option | Unwrap `some(...)`, falling back to `fallback` for `none(...)`. |
| [or_else_with](or_else_with) | option | Unwrap `some(...)`, calling `thunk()` for `none(...)`. |
| [pair?](pair-p) | Pairs | Return whether a value is a pair. |
| [pairs](pairs) | map | Zip two lists into a list of `[x, y]` pairs, bounded by the shorter input. |
| [parse_csv_row](parse_csv_row) | json | Parse one CSV row into an Outcome. |
| [parse_int](parse_int) | string | Parse an integer from a string, with optional explicit base. |
| [parse_jsonl_record](parse_jsonl_record) | json | Parse one JSONL object record into an Outcome. |
| [print](print) | I/O | Write values to standard output with a trailing newline. |
| [process_alive?](process_alive-p) | process | Check whether a process worker is still alive. |
| [protected_match](protected_match) | Configuration | Match a value while preserving the protected carrier boundary. |
| [quasiquoted_expr?](quasiquoted_expr-p) | syntax | Check whether `expr` is a quasiquoted form `(quasiquote ...)`. |
| [quoted_expr?](quoted_expr-p) | syntax | Check whether `expr` is a quoted form `(quote ...)`. |
| [rand](rand) | random | Advance an explicit RNG state and return `[next_rng_state, float]`. |
| [rand_flow](rand_flow) | random | Return a lazy seeded Flow of floats in `[0, 1)`. |
| [rand_int](rand_int) | random | Advance an explicit RNG state and return `[next_rng_state, int]`. |
| [rand_int_flow](rand_int_flow) | random | Return a lazy seeded Flow of integers in `[0, n)`. |
| [range](range) | list | Build a numeric range. |
| [rational](rational) | Numeric | Construct an exact reduced Rational from two Integers. |
| [read_file](read_file) | file | Read a UTF-8 text file from `path`. |
| [recursive_template](recursive_template) | Value templates | Construct a bounded self-recursive Template through an explicit named reference. |
| [reduce](reduce) | list | Fold a list from left to right. |
| [ref](ref) | ref | Create a synchronized ref, optionally with an initial value. |
| [ref_get](ref_get) | ref | Read the current value from a ref. |
| [ref_is_set](ref_is_set) | ref | Check whether a ref currently holds a value. |
| [ref_set](ref_set) | ref | Set a ref to `value` and return `value`. |
| [ref_update](ref_update) | ref | Apply `updater` to the current ref value atomically and store the result. |
| [refine](refine) | flow | Apply step functions left-to-right to each incoming flow item. |
| [refinement](refinement) | Value templates | Construct an inspectable refinement Template from a boolean predicate. |
| [refinement_match](refinement_match) | Value templates | Match a value against a refinement template. |
| [render_csv](render_csv) | Sheets | Render an immutable Sheet as deterministic CSV text. |
| [render_grid](render_grid) | io | Render a simple text grid to stdout. |
| [represent](represent) | Value templates | Attach a first-class representation facet to a value. |
| [representation_match](representation_match) | Value templates | Match a represented value against a representation template. |
| [rerank](rerank) | Retrieval | Construct a provenance-preserving reranker through an explicit provider boundary. |
| [rest](rest) | list | Return all elements except the first. |
| [restart_cell](restart_cell) | cell | Replace the cell state, clear cached failure, and mark the cell ready again. |
| [retrieve](retrieve) | Retrieval | Construct a retrieval callable through an explicit provider boundary. |
| [reverse](reverse) | list | Return a list with elements in reverse order. |
| [rng](rng) | random | Create an explicit deterministic RNG state from `seed`. |
| [row_get](row_get) | Sheets | Read one named value from a Sheet row representation. |
| [rows](rows) | Sheets | Return a Sheet's rows as ordered name/value pairs. |
| [rule_ctx](rule_ctx) | flow | Replace the running `ctx` for later `rules(..fns)` rules and later input items. |
| [rule_emit](rule_emit) | flow | Emit one output value from a `rules(..fns)` rule. |
| [rule_emit_many](rule_emit_many) | flow | Emit a list of output values from a `rules(..fns)` rule. |
| [rule_halt](rule_halt) | flow | Stop later `rules(..fns)` rules for the current input item. |
| [rule_set](rule_set) | flow | Replace the current record for later `rules(..fns)` rules on the same input item. |
| [rule_skip](rule_skip) | flow | Return `none` for a `rules(..fns)` rule with no effect. |
| [rule_step](rule_step) | flow | Replace `record`, replace `ctx`, and emit `out` in one `rules(..fns)` step. |
| [rules](rules) | flow | Apply rule functions left-to-right to each incoming flow item. |
| [run](run) | flow | Consume or traverse a list or Flow to completion and return nil. |
| [scan](scan) | flow | Stateful flow transform driven by `step`. |
| [secret_get](secret_get) | Configuration | Read and validate one protected secret through a provider. |
| [secret_get_or](secret_get_or) | Configuration | Read and validate one protected secret or use an explicit protected default. |
| [secret_view](secret_view) | Configuration | Construct a qualified protected-secret lookup callable over an explicit provider. |
| [select](select) | Sheets | Return a Sheet containing selected columns. |
| [self_evaluating?](self_evaluating-p) | syntax | Check whether a quoted expression is self-evaluating. |
| [send](send) | process | Enqueue `message` for a process mailbox. |
| [set](set) | eval | Rebind the nearest existing lexical name in a metacircular environment chain, or define it in the current frame when missing. |
| [set_entry_bytes](set_entry_bytes) | File / zip | Return a zip entry with replacement bytes. |
| [shape](shape) | Sheets | Return a Sheet's row and column counts. |
| [sheet](sheet) | Sheets | Construct an immutable Sheet from ordered columns. |
| [sheet_records](sheet_records) | Sheets | Eagerly convert a Sheet to an ordered List of row Maps, preserving raw keys and cells. Zero rows lose column schema; non-Sheet input raises TypeError. |
| [sleep](sleep) | Simulation | Block the Python reference host for a number of milliseconds. |
| [some](some) | option | Wrap a present value in the Option success form `some(value)`. |
| [some?](some-p) | option | Check whether a value is `some(...)`. |
| [sort_rows](sort_rows) | Sheets | Stably order Sheet rows with a strict-boolean comparator over row pairs. The pinned C++ host supports this under `sheet_relational`. |
| [spawn](spawn) | process | Create a process handle backed by a host-thread mailbox worker. |
| [split](split) | string | Split `value` on the explicit separator `sep`. |
| [split_whitespace](split_whitespace) | string | Split a string on runs of whitespace. |
| [starts_with](starts_with) | string | Check whether a string starts with a prefix. |
| [stdin](stdin) | I/O | Return the Python-host standard-input source capability. |
| [step_ctx](step_ctx) | flow | Replace the running `ctx` for later `refine(..steps)` steps and later input items. |
| [step_emit](step_emit) | flow | Emit one output value from a `refine(..steps)` step. |
| [step_emit_many](step_emit_many) | flow | Emit a list of output values from a `refine(..steps)` step. |
| [step_halt](step_halt) | flow | Stop later `refine(..steps)` steps for the current input item. |
| [step_set](step_set) | flow | Replace the current record for later `refine(..steps)` steps on the same input item. |
| [step_skip](step_skip) | flow | Return `none` for a `refine(..steps)` step with no effect. |
| [step_step](step_step) | flow | Replace `record`, replace `ctx`, and emit `out` in one `refine(..steps)` step. |
| [stream_cons](stream_cons) | stream | Construct a stream node from a head value and delayed tail function. |
| [stream_filter](stream_filter) | stream | Lazily keep only stream elements where `pred(x)` is `true`. |
| [stream_head](stream_head) | stream | Return the head value of a stream pair. |
| [stream_map](stream_map) | stream | Lazily map a function over a stream. |
| [stream_tail](stream_tail) | stream | Force and return the tail of a stream pair. |
| [stream_take](stream_take) | stream | Materialize the first `n` stream elements as an ordinary list. |
| [strip_representation](strip_representation) | Value templates | Remove one matching representation facet from a represented value. |
| [sum](sum) | math | Add all numeric elements of a list. |
| [symbol_expr?](symbol_expr-p) | syntax | Check whether a quoted expression is a symbol/variable expression. |
| [tagged_list?](tagged_list-p) | syntax | Check whether `expr` is a pair chain whose first item equals `tag`. |
| [take](take) | list | Take the first `n` items from a list. |
| [tap](tap) | fn | Call `fn(value)` for side effects and return `value` unchanged. |
| [tee](tee) | flow | Split one input flow into two lazy branch flows. |
| [template_description](template_description) | Value templates | Return the inert structural description of a supported Template, or absence for an opaque Template. |
| [template_schema](template_schema) | Value templates | Generate a faithful JSON Schema for a supported inspectable Template, or fail deterministically for an unsupported one. |
| [text_of_quotation](text_of_quotation) | syntax | Return the contents of a quoted form. |
| [then_find](then_find) | option | Find `needle` in a string target within a pipeline, returning its index as an Option. |
| [then_first](then_first) | option | Take the first element of a list target within a pipeline, as an Option. |
| [then_get](then_get) | option | Look up `key` in a map target within a pipeline, returning an Option. |
| [then_nth](then_nth) | option | Take the element at `index` of a list target within a pipeline, as an Option. |
| [trace](trace) | fn | Log `label` and `value` for pipeline debugging, then return `value` unchanged. |
| [trim](trim) | string | Trim leading and trailing whitespace. |
| [trim_end](trim_end) | string | Trim trailing whitespace. |
| [trim_start](trim_start) | string | Trim leading whitespace. |
| [unwrap_or](unwrap_or) | option | Unwrap `some(...)`, returning `default` for `none(...)`. |
| [update_entry_bytes](update_entry_bytes) | File / zip | Return a zip entry after applying a bytes updater. |
| [upper](upper) | string | Convert a string to uppercase. |
| [utf8_decode](utf8_decode) | Encoding | Decode a byte value as UTF-8 text. |
| [utf8_encode](utf8_encode) | Encoding | Encode a string as UTF-8 bytes. |
| [validate_each](validate_each) | validation | Apply a validator to each item in a list or Flow and return Outcomes. |
| [validate_field](validate_field) | validation | Validate a record field with a predicate and return an Outcome. |
| [validate_optional](validate_optional) | validation | Validate an optional record field and return an Outcome. |
| [validate_record](validate_record) | validation | Compose field validators over one record and return a record-level Outcome. |
| [validate_required](validate_required) | validation | Require a record field and return an Outcome. |
| [where](where) | Sheets | Return a Sheet containing rows accepted by a predicate. |
| [with_column](with_column) | Sheets | Append a canonically distinct column to a fresh Sheet. The values List must match the stored row count. |
| [write](write) | io | Write the display form of `value` to `sink` without a trailing newline. |
| [write_file](write_file) | file | Write UTF-8 text content to `path`. |
| [writeln](writeln) | io | Write the display form of `value` to `sink` followed by a newline. |
| [zip](zip) | flow | Combine two flows into a flow of pairs. |
| [zip_entries](zip_entries) | File / zip | Read a zip archive into a list of entry values. |
| [zip_read](zip_read) | file | Create a lazy Flow of zip entries from `path`. |
| [zip_write](zip_write) | file | Write zip items to `path` from a Flow or list. |
