System prompt can be specified in the prompt template field according to the following rule:
```
[system](<system prompt>)
<template>
```

Example:
```
[system](You are a helpful, respectful and honest assistant.)
### User: {{prompt}}
### Assistant:
```