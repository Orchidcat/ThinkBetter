#AI/组成部分 

**让数字有意思**

分词之后，每个词都只是一个编号。cat（猫）是 9246，dog（狗）是 4821。这些编号只是标签，9246 本身没有任何意义。模型没法从 9246 这样的数字里学东西，因为 9246 离 4821 并不比离 279 更近，它们只是随手分配的 ID。

嵌入把这个编号变成一个向量。向量就是一串小数。GPT-2 里每个词变成 768 个数。这些数不是随便定的：意思相近的词，数字串也相近；意思不同的词，数字串也不同。

没有嵌入，模型就得直接拿 token 编号做数学。想象把两个词加起来：king（国王）的编号是 9246，queen（女王）是 9247，加起来是 18493。这个数没有意义，也不对应任何有意义的词。模型没法从编号里学东西。

有了嵌入，模型处理的是连续的向量。king 的向量大概是 [0.3, -0.5, 0.8, ...]，queen 是 [0.2, -0.6, 0.7, ...]，接近但不相同。模型可以算 king 减 man（男人）加 woman（女人），得到一个非常接近 queen 的向量。这叫嵌入的算术性质。









参考：
[https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/embeddings.md](https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/embeddings.md)