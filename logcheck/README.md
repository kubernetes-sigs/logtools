This directory contains a linter for checking log calls. It was originally
created to detect when unstructured logging calls like `klog.Infof` get added
to files that should only use structured logging calls like `klog.InfoS`
and now also supports other checks.

# Installation

`go install sigs.k8s.io/logtools/logcheck`

# Usage

`$logcheck.go <package_name>`
`e.g $logcheck ./pkg/kubelet/lifecycle/`

# Configuration

Checks can be enabled or disabled globally via command line flags and env
variables. In addition, the global setting for a check can be modified per file
via a configuration file. That file contains lines in this format:

```
<checks> <regular expression>
```

`<checks>` is a comma-separated list of the names of checks that get enabled or
disabled when a file name matches the regular expression. A check gets disabled
when its name has `-` as prefix and enabled when there is no prefix or `+` as
prefix. Only checks that are mentioned explicitly are modified. All regular
expressions are checked in order, so later lines can override the previous
ones.

In this example, checking for klog calls is enabled for all files under
`pkg/scheduler` in the Kubernetes repo except for `scheduler.go`
itself. Parameter checking is disabled everywhere.

```
klog,-parameters k8s.io/kubernetes/pkg/scheduler/.*
-klog k8s.io/kubernetes/pkg/scheduler/scheduler.go
```

The names of all supported checks are the ones used as sub-section titles in
the next section.

# Checks

## structured (enabled by default)

Unstructured klog logging calls are flagged as error.

## contextual (disabled by default)

None of the klog logging methods may be used. This is even stricter than
`unstructured`. Instead, code should retrieve a logr.Logger from klog and log
through that.

klog calls that are needed to manage contextual logging, for example
`klog.Background`, are still allowed.

Which of the klog functions are allowed is compiled into the logcheck binary.
For functions or methods defined elsewhere, a special `//logcheck:context` can
be added to trigger a warning about usage of such an API when contextual
checking is enabled. Here is an example:

    //logcheck:context // Foo should not be used in code which supports contextual logging.
    func Foo() { ... }

The additional explanation is optional. The default is the text above. It is recommended
to mention what should be used instead, for example like this:

    //logcheck:context // FooWithContext should be used instead of Foo in code which supports contextual logging.
    func Foo() { ... }
    
    func FooWithContext(ctx context.Context) { .... }

## parameters (enabled by default)

This ensures that if certain logging functions are allowed and are used, those
functions are passed correct parameters.

### all calls

Format strings are not allowed where plain strings are expected.

### structured logging calls

Key/value parameters for logging calls are checked:

- For each key there must be a value.
- Keys must be constant strings.

This also warns about code that is valid, for example code that collects
key/value pairs in an `[]interface` variable before passing that on to a log
call. Such valid code can use `nolint:logcheck` to disable the warning (when
invoking logcheck through golangci-lint) or the `parameters` check can be
disabled for the file.

#### log call wrappers

Projects often wrap the structured logging calls in their own helper so that
call sites look like `myLog("some message", "key", value)`. Because the
key/value pairs are forwarded through a variadic parameter, logcheck cannot see
them at the wrapper's call sites and would normally leave them unchecked. A
`//logcheck:wrapper` marker tells logcheck to apply the same key/value checks to
every call site of the wrapper:

    //logcheck:wrapper
    func myLog(msg string, keysAndValues ...interface{}) {
        klog.InfoS(msg, keysAndValues...)
    }

The marker is also valid on a function-typed variable, and variables that are
initialized directly from a known klog structured logging function (for example
`var myLog = klog.InfoS`) are detected automatically without a marker.

Some wrappers accept the key/value pairs as an explicit `[]interface{}` slice
instead of a variadic parameter. For those, use `//logcheck:wrapper(<index>)`,
where `<index>` is the **zero-based** position of the slice parameter in the
function signature:

    //logcheck:wrapper(1)
    func myLog(msg string, keysAndValues []interface{}) {
        klog.InfoS(msg, keysAndValues...)
    }

The index must point at a non-variadic `[]interface{}` parameter. An index that
is out of range, points at a parameter of a different type, or points at the
variadic parameter is reported as an error, as is a marker whose argument is not
a non-negative integer (for example `//logcheck:wrapper(foo)`).

Limitation: for the `//logcheck:wrapper(<index>)` form, logcheck can only check
the key/value pairs when the slice is written as a literal at the call site, for
example `myLog("msg", []interface{}{"key", value})`. When the slice is built
elsewhere and passed in as a variable, its contents are opaque to logcheck and
the call site is not checked.

## with-helpers (disabled by default)

`logr.Logger.WithName`, `logr.Logger.WithValues` and `logr.NewContext` must not
be used.  The corresponding helper calls from `k8s.io/klogr` should be used
instead. This is relevant when support contextual logging is disabled at
runtime in klog.

## verbosity-zero (enabled by default)

This check flags all invocation of `klog.V(0)` or any of it's equivalent as errors

## verbosity-error (enabled by default)

`logger.V(5).Error` for a `logr.Logger` instance is identical to `logger.Error`
because `logger.V(5)` is just another `Logger` instance and `Error` bypasses
all verbosity checks. This is different from `klog.V(5).ErrorS`, which does
the verbosity check.

If the call really is an `Error` log call, i.e. with "an admin must know about
this" importance, then the preceding `V()` should be removed. If the semantic
from klog is desired, then the corresponding go-logr call is
`logger.V(5).Info`, with the error passed in a `"err", error` key/value
pair - at least in Kubernetes. Other projects may have different naming
conventions.

## key (enabled by default)

This check flags check whether name arguments are valid keys according to the
[Kubernetes guidelines](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-instrumentation/migration-to-structured-logging.md#name-arguments).

## value (disabled by default)

This check flags types that inherit an incomplete `fmt.Stringer`
implementation from an embedded field, for example a config struct embedding
`metav1.TypeMeta`: the inherited `String()` covers only a subset of the
value. Implement `String()` for the type itself instead.

## nil-stringer (enabled by default)

This check flags pointer values in structured logging calls whose
`fmt.Stringer` implementation panics when the pointer is nil because calling
`String()` must dereference the pointer, for example `*metav1.Time`. klog
recovers from that panic and logs
`key="<panic: runtime error: invalid memory address or nil pointer dereference>"`
instead of the value; other `logr.Logger` implementations may crash. Wrap
the value with
[`klog.SafePtr`](https://pkg.go.dev/k8s.io/klog/v2#SafePtr).

The pointer gets dereferenced when `String()` has a value receiver and when
it is promoted from a field that is embedded by value, even if the method
itself has a nil-safe pointer receiver. A `String()` method declared with a
pointer receiver on the type itself is not flagged because such methods can
handle nil themselves, like `*net.IPNet` does. Values that provably cannot
be nil (taking the address of a value, `new`) are also not flagged.

Known limitations, kept out of scope deliberately:

- Only `fmt.Stringer` is checked. Logging implementations may also call
  `error`, `logr.Marshaler` or `encoding.TextMarshaler` methods, which can
  panic the same way.
- Whether a flagged pointer can actually be nil at the call site is not
  analyzed, so never-nil pointers may be flagged. Wrapping them with
  `klog.SafePtr` is harmless.

## deprecations (enabled by default)

This checks detects the usage of deprecated `klog` helper functions such as `KObjs` and suggests
a suitable alternative to replace them with.

## logger-constructor (disabled by default)

This check only has an effect when `contextual` is also enabled.

Some functions or methods accept a configuration struct that has an optional
`Logger *logr.Logger` field (or a field using an alias for that type, such as
`klog.Logger`), for example
[`workqueue.TypedDelayingQueueConfig`](https://pkg.go.dev/k8s.io/client-go/util/workqueue#TypedDelayingQueueConfig).
When that field is left unset, contextual logging does not work as intended
for whatever gets constructed from the configuration struct.

This check flags call sites where such a struct is constructed without
setting the `Logger` field. It is based on a best-effort, intraprocedural data
flow analysis: the value passed for the configuration struct parameter must
either be a composite literal or a local variable that was initialized with a
composite literal (optionally followed by `variable.Logger = ...`
assignments) earlier in the same function.

Anything else cannot be analyzed with this approach. In particular, when a
function itself receives such a configuration struct as a parameter and just
passes it on to another function, whether the `Logger` field was set depends
on the immediate caller, which cannot be determined locally. Such call sites
are silently skipped instead of risking a false positive.

# Golangci-lint

Logcheck needs to be built as a plugin to golangci-lint to be executed as a
private linter. There are two plugin systems in golangci-lint, and the following
instructions apply to the [Module Plugin System](https://golangci-lint.run/plugins/module-plugins/)
(introduced since v1.57.0), which is a supported approach to run Logcheck in golangci-lint.

One will have to build a custom golangci-lint binary by doing:

(1) Create a `.custom-gcl.yml` file at the root of the repository if you have not
done so, add the following content:

```yaml
version: v1.59.1
plugins:
    - module: "sigs.k8s.io/logtools"
      import: "sigs.k8s.io/logtools/logcheck/gclplugin"
      version: latest
```

(2) Add logcheck to the linter configuration file `.golangci.yaml`:

```yaml
# This config disables all other linters and only runs logcheck
# Configure the linters as all other linters. This is mostly
# for brevity.
linters:
  disable-all: true
  enable:
    - logcheck

linters-settings:
  custom:
    logcheck:
      type: "module"
      description: structured logging checker
      original-url: sigs.k8s.io/logtools/logcheck
      settings:
        check:
          contextual: true
        config: |
          structured .*
          contextual .*

```

(3) Build a custom golangci-lint binary with logcheck included:

```sh
golangci-lint custom
```

(4) Run the custom binary instead of golangci-lint:

```sh
# Arguments are the same as `golangci-lint`.
./custom-gcl run ./...
```
