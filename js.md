## 异步迭代器 for await...of
循环中需要异步

× forEach await 回跳出循环

√ for await of  会按照循环 得到最后结果    循环等待每个Promise对象变为resolved状态才进入下一步