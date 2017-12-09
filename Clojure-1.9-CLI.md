Running via the new Clojure 1.9 `clojure` and `clj` tools is generally the same as running in an [unmanaged][bare] environment. We'll expand that example with a simple project below.

First we create our project directory structure.

```bash
$ mkdir -p demo-project/{classes,src/demo}
$ cd demo-project
```

And our `deps.edn` file in the root `demo-project` directory:

```clojure
{:paths ["src" "classes"]
 :deps {jmh-clojure {:mvn/version "0.1.7"}}}
```

The `classes` directory is added to the class path via the `:paths` section. Alternatively, you could use an [alias][alias] and `:extra-paths`. We keep it simple here.

Note that, like the previously mentioned example, it is vital that the `classes` directory exists before running or else it will not be found on the class path.

Now we'll populate our `src` directory. First, our core namespace in `src/demo/core.clj`:

```clojure
(ns demo.core)

(defn spin []
  (Thread/sleep 100))
```

And the main runner namespace in `src/demo/run.clj`:

```clojure
(ns demo.run
  (:require [jmh.core :as jmh]
            [clojure.edn :as edn]))

(def bench-env
  (-> "benchmarks.edn" slurp edn/read-string))

(defn -main [& [arg]]
  (let [bench-opts (edn/read-string arg)]
    (prn (jmh/run bench-env bench-opts))))
```

For this simple example we put the runner in our `src` directory. Normally, it would probably be placed in an auxiliary `scripts` directory or similar.

The above file reads our benchmarks from the arbitrarily chosen `benchmarks.edn` file. We place it in our root `demo-project` directory along side our `deps.edn` file:

```clojure
{:benchmarks [demo.core/spin]}
```

Finally, to run our benchmarks.

```bash
$ clj -m demo.run '{:type :test}'
# => ({:mode :single-shot, :score [0.10025 "s/op"], :fn demo.core/spin #_...})
```

That should be a sufficient start to branch out from. Please see the *Deps and CLI* [docs][docs] for more information.

Lastly, it should be mentioned that if using Leiningen, the [`lein-jmh`][lein-jmh] plugin automates the entire process outlined above. It also provides some additional convenience features like sorting, table output, and more that would need to be implemented manually in our runner namespace above.



[alias]:     https://clojure.org/guides/deps_and_cli#extra_paths
[bare]:      https://github.com/jgpc42/jmh-clojure/wiki/Bare-REPL
[docs]:      https://clojure.org/reference/deps_and_cli
[lein-jmh]:  https://github.com/jgpc42/lein-jmh
