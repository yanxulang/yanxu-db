# 贡献指南

## 开发环境

- 言序 1.2.1；
- Git；
- 能访问清单中三个稳定依赖标签的本地包缓存或网络。

## 本地检查

```sh
find src tests examples benchmarks integration -name '*.yx' -exec yanxu 格 --写 {} \;
find src tests examples benchmarks integration -name '*.yx' -exec yanxu 查 {} \;
yanxu 试 tests --json
for file in tests/*.yx; do yanxu 字节 "$file"; done
for file in examples/*.yx integration/*.yx; do yanxu "$file"; yanxu 字节 "$file"; done
for file in benchmarks/*.yx; do yanxu --max-steps 10000000 "$file"; yanxu --max-steps 10000000 字节 "$file"; done
yanxu 包 锁 .
yanxu 包 锁 --离线 .
yanxu 编 . -o /tmp/yanxu-db.yxb --release
```

## 设计要求

- 核心包只定义数据库边界，不加入 ORM 模型行为或厂商线协议；
- 新能力必须可由驱动准确发现，不得用内存实现冒充生产数据库；
- 参数值不得进入 SQL、错误或日志；标识名必须经过方言引用；
- 同步超时和取消要明确协作边界，只有驱动声明原生取消时才调用取消器；
- 新增协议成员需同步更新函数适配器、租约、示例、API 和兼容性说明；
- 连接、事务、语句和池项的失败路径必须有回收测试。

每个独立行为使用单独提交，拉取请求使用普通合并保留提交历史。
