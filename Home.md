Welcome to the HelloWorldProjectOfKagol wiki!
# 一级标题
## 二级标题

```
    const good = 'Good dog';
    const bad = 'Bad dog';
    console.log('good:', good);
    console.log('bad:', bad);

    const result = diff(good, bad);
    console.log('result:', result);
    // [[-1, "Goo"], [1, "Ba"], [0, "d dog"]]

    // Respect suggested edit location (cursor position), added in v1.1
    const diffContent = diff('aaa', 'aaaa', 1);
    console.log('diffContent:', diffContent);
    // [[0, "a"], [1, "a"], [0, "aa"]]

    // For convenience
    console.log(diff.INSERT);
    console.log(diff.EQUAL);
    console.log(diff.DELETE);
```