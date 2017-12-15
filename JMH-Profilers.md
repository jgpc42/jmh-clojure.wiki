JMH contains support for various [profilers][profs], which can be selectively enabled when running benchmarks. Those available on your machine/jdk can be listed with `jmh.core/profilers`. We can also list this information using [lein-jmh][lein-jmh]:

```bash
$ lein jmh :profilers
```

Which, on my machine, yields the following output:

```
:name       :desc
----------  -----------------------------------------------------------------------------
cl          Classloader profiling via standard MBeans
comp        JIT compiler profiling via standard MBeans
gc          GC profiling via standard MBeans
hs_cl       HotSpot (tm) classloader profiling via implementation-specific MBeans
hs_comp     HotSpot (tm) JIT compiler profiling via implementation-specific MBeans
hs_gc       HotSpot (tm) memory manager (GC) profiling via implementation-specific MBeans
hs_rt       HotSpot (tm) runtime profiling via implementation-specific MBeans
hs_thr      HotSpot (tm) threading subsystem via implementation-specific MBeans
pauses      Pauses profiler
safepoints  Safepoints profiler
stack       Simple and naive Java stack profiler
```

Let's try a few out. Again, using `lein-jmh`:

```bash
$ lein jmh '{:profilers ["cl" "gc"]}'
```

Which eventually will emit something like this:

```clojure
({:fn some.ns/benchmark,
  #_...
  :profilers
  {"class.load" {:samples 10, :score [1.34034 "classes/sec"], :score-error 0.777622},
   #_...
   "gc.time" {:samples 10, :score [40.0 "ms"]}}})
```

Unfortunately, some profilers don't provide all (or any) of their data in an easily-accessible way. Let's try the `"stack"` profiler:

```clojure
$ lein jmh '{:profilers "stack"}'
```

Which yields:

```clojure
({#_...
  :profilers
  {"stack" {:samples 1, :score [NaN "---"]}}})
```

What's going on here? It turns out that, currently, this profiler only reports its [findings][stack] via the JMH raw-text runner [format][text]. For profilers like this, we can only see their results by enabling the JMH `:status` log during our run:

```clojure
$ lein jmh '{:profilers "stack", :status true}'
```

In this case, the profiler data will labeled with the `Stack profiler:` sub-heading at the end of the log output under a `Secondary result ...` header.

Hopefully, in a future JMH [version][jmh], this reporting deficiency will be addressed.

For more on profiling, see [this][blog] great blog post.



[blog]:      http://java-performance.info/introduction-jmh-profilers/
[jmh]:       http://hg.openjdk.java.net/code-tools/jmh
[lein-jmh]:  https://github.com/jgpc42/lein-jmh
[profs]:     http://hg.openjdk.java.net/code-tools/jmh/file/1ddf31f810a3/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_35_Profilers.java#l56
[stack]:     http://hg.openjdk.java.net/code-tools/jmh/file/1ddf31f810a3/jmh-core/src/main/java/org/openjdk/jmh/profile/StackProfiler.java#l276
[text]:      http://hg.openjdk.java.net/code-tools/jmh/file/1ddf31f810a3/jmh-core/src/main/java/org/openjdk/jmh/runner/format/TextReportFormat.java#l203
