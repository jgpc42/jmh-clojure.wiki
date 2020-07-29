**Note:** there is an updated version of this example [here][talk].

Continuing our example from the [README][readme], we'll now show how running benchmarks in the same process can sometimes influence results. Below, we use the `run-expr` macro and the `bench-opts` from before to manually run our benchmarks.

```clojure
(require '[demo.core :as demo]
         '[demo.utils :as utils])

(def bench-fns [[:str utils/make-str]
                [:vec utils/make-vec]])

(for [count [31 100000]
      [name make] bench-fns
      :let [idx (* 0.5 count)
            val (make count)
            result (jmh/run-expr (demo/value-at val idx) bench-opts)]]
  {:tag [name count], :score (:score result)})
;; => ({:tag [:str 31],     :score [1.29379504484452E8 "ops/s"]}
;;     {:tag [:str 100000], :score [1.39374070077195E8 "ops/s"]}
;;     {:tag [:vec 31],     :score [7.9548957250226E7 "ops/s"]}
;;     {:tag [:vec 100000], :score [5.8700906284802E7 "ops/s"]})
```

Notice how the `:str` results remain consistent with the previous results, but the first `:vec` result is slower than before. For example, let's try interleaving calls to each implementation of `value-at`.

```clojure
(for [[name make] bench-fns
      count [31 100000]
      :let [idx (* 0.5 count)
            val (make count)
            result (jmh/run-expr (demo/value-at val idx) bench-opts)]]
  {:tag [name count], :score (:score result)})
;; => ({:tag [:str 31],     :score [1.28725659977987E8 "ops/s"]}
;;     {:tag [:vec 31],     :score [8.4931939178099E7 "ops/s"]}
;;     {:tag [:str 100000], :score [8.4740128604998E7 "ops/s"]}
;;     {:tag [:vec 100000], :score [6.1636447829743E7 "ops/s"]})
```

Now the second `:str` result is slower than the first. Actually, both of the above results are misleading. Over ten [runs][results], the manual results are more varied (the criterium [results][criterium] show a similar trend), while the forked [results][forked] remain mostly consistent, with only one or two outliers. A likely explanation is found in the javadoc [here][forking].

Sometimes however, benchmarking within the same JVM process is what you want. But we don't have to resort to benchmarking manually like above. Simply specifying `:fork 0` in the `bench-opts` above accomplishes the same thing.

Finally, I should mention that we could probably achieve even more consistency with the initial forked runs by omitting the `:quick` option type.



[criterium]:  https://gist.github.com/jgpc42/4d8a828f8d0739748afa71035f2b2c9c#file-results-edn-L157
[forked]:     https://gist.github.com/jgpc42/4d8a828f8d0739748afa71035f2b2c9c#file-results-edn-L1
[forking]:    http://hg.openjdk.java.net/code-tools/jmh/file/1ddf31f810a3/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_12_Forking.java
[readme]:     https://github.com/jgpc42/jmh-clojure#quick-start
[results]:    https://gist.github.com/jgpc42/4d8a828f8d0739748afa71035f2b2c9c#file-results-edn-L53
[talk]:       https://github.com/jgpc42/london-clojurians-jmh-talk-2020
