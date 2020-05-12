Discuss this example here: https://github.com/orgs/contextual-contribs/teams/dream-team/discussions/1

Discuss this example here: https://github.com/orgs/contextual-contribs/teams/dream-team/discussions/1

**Javascript**
155 chars
```
greetByName('Jack')

function greetByName(sName) {
    if (!sName) {
        console.log ('Hi');
        }
    else {
        console.log ('Hello, ' + sName);
        };
    };
```

**contextual**
with boolean test and parameter-list: 73 chars

```
greetByName 'Jack'

greetByName sName
    !isNull
        Say 'Hello ' sName
        Say 'Hi'
```
without parameter-list: 67 chars
````
greetByName
    !isNull
        Say 'Hello ' sName
        Say 'Hi'
````
without boolean test: 53 chars
```
greetByName sName
    Say 'Hello ' sName
    Say 'Hi'
```
without test or parameters: 47 chars
```
greetByName
    Say 'Hello ' sName
    Say 'Hi'
```