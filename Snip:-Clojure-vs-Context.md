**CLOJURE**

https://www.tutorialspoint.com/clojure/clojure_basic_syntax.htm
<pre>(ns clojure.examples.hello
	(:gen-class))

(defn hello-world [username]
(println (format "Hello, %s" username)))

(hello-world "Jack")</pre>

**CONTEXT**
<pre>
hello-world
    log 'Hello, ' .

hello-world 'Jack'
</pre>