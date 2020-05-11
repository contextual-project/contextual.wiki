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

or MAYBE
51 chars

```
greetByName sName
    Say 'Hello ' sName
    Say 'Hi'
```
