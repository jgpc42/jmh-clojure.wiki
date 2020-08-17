## Examples
* [[Extended]]
  - Continuation of the [quick start][readme] example from the README.
* [[Bare REPL]]
  - Instructions on how to run in an unmanaged environment.
* [[Clojure 1.9 CLI]]
  - Running using [`tools.deps.alpha`][deps] and the new Clojure 1.9 command-line [tools][tools].

## Topics
* [[Direct Linking]]
  - How to easily use this feature with JMH forks.
* [[Fn Expressions]]
  - Best-practices concerning the use of function expressions.
* [[How It Works]]
  - Low-level details on how benchmarks are compiled for use with JMH.
* [[JMH Profilers]]
  - Utilize JMH's built-in profiler support.
    - Also provides an [example][extprof] of configuring an external [JFR][jfr] profiler.
* [[Overhead]]
  - Comparison between a benchmark written in Java and an equivalent in Clojure.

## Other
* [[Caveat]]
  - Standard warning about benchmarking on the JVM.

## References
* [Documentation][doc]
* [Sample File][sample]



[deps]:     https://github.com/clojure/tools.deps.alpha
[doc]:      https://jgpc42.github.io/jmh-clojure/doc
[extprof]:  https://github.com/jgpc42/jmh-clojure/wiki/JMH-Profilers#external-profilers
[jfr]:      https://docs.oracle.com/javacomponents/index.html
[readme]:   https://github.com/jgpc42/jmh-clojure#quick-start
[sample]:   https://github.com/jgpc42/jmh-clojure/blob/master/resources/sample.jmh.edn
[tools]:    https://clojure.org/guides/deps_and_cli
