#AI/组成部分 

把文字变成数字；

BPE 是字节对编码（Byte Pair Encoding）的缩写，是语言模型读文本时做的第一件事。BPE 把 `The cat sat on the mat` 这样的句子变成一串数字，比如 `[464, 3797, 3332, 319, 262, 2603]`。

### 发明
BPE 在 1994 年被发明出来，最初是一种数据压缩算法。2016 年，Google 的研究者为了在机器翻译里更好地处理生僻词，把它用到了语言上。GPT-1 在 2018 年采用了它，之后所有 GPT 模型都在用。


参考 [https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/bpe_tokenization.md](https://github.com/l0K1ngg/how-to-train-your-gpt-zh/blob/main/explanations%20and%20examples%20WIP/bpe_tokenization.md)