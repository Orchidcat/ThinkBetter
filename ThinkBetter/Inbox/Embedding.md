#AI/组成部分 

**让数字有意思**

分词之后，每个词都只是一个编号。cat（猫）是 9246，dog（狗）是 4821。这些编号只是标签，9246 本身没有任何意义。模型没法从 9246 这样的数字里学东西，因为 9246 离 4821 并不比离 279 更近，它们只是随手分配的 ID。

嵌入把这个编号变成一个向量。向量就是一串小数。GPT-2 里每个词变成 768 个数。这些数不是随便定的：意思相近的词，数字串也相近；意思不同的词，数字串也不同。











参考：
[https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/embeddings.md](https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/embeddings.md)