# 记录一些TS的奇技淫巧2333

## Omit

- Omit<T,K>类型让我们可以从另一个对象类型中剔除某些属性，并创建一个新的对象类型：T：是对象类型名称，K：是剔除T类型中的属性名称。

- Q.实现一个工具类型：SomeRequired<T,K>，作用是将对象 T 内，属于 K 的 key 标记为 required，其他的保持原样。

```ts
type SomeRequired<T, K extends keyof T> = Omit<T, K> & Required<Pick<T, K>>;
```

- A.先从T中剔除K，得到新的对象类型；从T中选出K并标记为Required得到新的对象类型；合并这两个类型得到想要的类型。

## Required

- 。。。


## Pick

- ...


## &符号

- 。。。