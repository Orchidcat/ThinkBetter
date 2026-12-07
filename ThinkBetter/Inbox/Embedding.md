#AI/组成部分 

**让数字有意思**

分词之后，每个词都只是一个编号。


嵌入是表示一个词的意思的一串数字。意思相近的词，数字串也相近；意思不同的词，数字串也不同。

### point
嵌入表一开始是随机的。训练根据词出现的上下文把它们挪来挪去，训练够了，空间就自己组织起来。国王减男人加女人等于女王，这不是编程写进去的，是模型自己发现的。

嵌入层就是一张查找表，里面没有数学运算。给它一个 token 编号，它还你一个向量。这个向量就是这个词在「意思空间」里的坐标。模型对一个词的全部了解，都压缩在这 768 个数里。

### 发明
词嵌入的想法由来已久。2013 年 Google 发表了 Word2Vec，它第一个展示了词向量能捕捉意思上的关系。Transformer 里的嵌入层是 Word2Vec 的直系后代，区别在于 Word2Vec 的嵌入是预先算好、固定不变的，而 Transformer 的嵌入是在训练中从零学出来的，会适应模型正在学的具体任务。









参考：
[https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/embeddings.md](https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/embeddings.md)