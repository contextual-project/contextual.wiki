Discuss this example here: https://github.com/orgs/contextual-contribs/teams/dream-team/discussions/1

**Javascript (?)**
189 chars

```
let greetByName = (possiblyNullName) => {
    let optionName = Js.Nullable.toOption(possiblyNullName);
    switch (optionName) {
        | None => "Hi"
        | Some(name) => "Hello " ++ name
        }
    };
```

**contextual**
62 chars

```
greetByName sName
    isNull
        Say 'Hi'
        Say 'Hello ' sName
```

or maybe
51 chars

```
greetByName sName
    Say 'Hello ' sName
    Say 'Hi'
```
or even
45 chars

```
greetByName
    Say 'Hello ' sName
    Say 'Hi'
```

[[Category:Snippet]] 