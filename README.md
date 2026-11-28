# 演练脚本的结构化并发与异常归属

这里保存用于办公室和课堂联调的虚构数据。samples/lesson.txt 是源文本，samples/records.json 是配套输入，样本编号和所有动作均为模拟。

## 资料契约

虚拟时间 tick 从零开始。同一时刻先处理已产生的 reply，再判断 deadline。release_ack 从模拟黑板发出，并指向原处置。组主要异常属于第一个未被本地处理的失败；清理失败单独可见。

## 读取资料

使用 Python 3.11 或更新版本，程序只使用标准库。在根目录运行 `python3 -m unittest -v` 检查交接工具和样本。运行 `python3 source_bundle.py` 可查看源行数与输入项，增加 --source 可原样查看源文本。第一个可选位置参数接受另一份具有同样结构的目录。bundle.json 记录源文本和数据文件的 SHA-256。
