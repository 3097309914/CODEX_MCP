这是很常见的现象，不代表“同样的代码后面真的越来越快很多”，更像是**第一次在付启动成本，后面吃到了缓存和预热红利**。

从你这段代码看，循环里每次都在做这些事：读取同一张图、颜色转换、调用 `Third.encryption(img)`、调用 `Third.decryption(...)`、再写回磁盘。

你看到的结果：

- 第 1 次加密约 `0.54s`，解密约 `0.29s`
- 后面大多数只有 `0.00x s`
- 甚至出现 `0.0`

通常可以这样理解。

### 1. 第一次慢，是“冷启动”

第一次执行时，往往会发生这些额外开销：

- Python/NumPy/OpenCV 的内部模块首次真正运行
- `Third.encryption()` 里如果有大数组初始化、随机表生成、模型加载、密钥扩展、内存申请，第一次都会更慢
- 读同一张图片 `./000000000081.jpg` 时，第一次可能是磁盘真实读取，后面大概率直接走**操作系统页缓存**
- `cv2.imwrite(...)` 第一次也可能触发编码器初始化、文件缓冲建立

所以第 1 次经常不是“纯算法时间”，而是：

> 算法时间 + 初始化时间 + 缓存未命中时间

后面才更接近：

> 算法时间

------

### 2. 后面更快，是缓存命中

你每次都处理**同一张图**，而且输出文件名也固定：

- 输入图像容易被 OS 文件缓存命中
- Python 对象分配器、NumPy/OpenCV 的内部内存池也可能复用
- CPU 指令缓存、数据缓存也会逐步命中更多热点路径

所以虽然“代码一样”，但**运行环境已经不一样了**。

------

### 3. `0.0` 不是真的 0 秒，是计时精度和显示问题

你打印出 `0.0`，基本不可能真的是零耗时，更可能是：

- 你用的计时函数精度不够
- 或者时间太短，被四舍五入/截断成了 `0.0`

例如如果你用的是 `time.time()`，对这种几毫秒级操作就不太合适。
更适合用：

```python
import time

start = time.perf_counter()
# 代码
end = time.perf_counter()
print(end - start)
```

`perf_counter()` 专门适合做这种短时间性能测试。

------

### 4. 你测到的，不一定只是“加密算法时间”

从你给的主程序看，循环里除了加解密，还包含：

- `cv2.imread`
- `cv2.cvtColor`
- 熵计算 `matrixshannon`
- `cv2.imwrite`

而你贴出来的“加密时间/解密时间”大概率是在 `Third.encryption` / `Third.decryption` 内部计的。

这意味着：

- 你看到的是**函数内部某一段**的时间
- 不是整轮处理总时间
- 第一次慢，也可能是函数内部第一次初始化了某些状态

如果 `Third.py` 里有全局变量、懒加载、查找表生成、模型初始化，那么第一次慢就更正常。

------

### 5. 为什么“每次操作一样”却时间不同

因为程序运行时间不只由“代码文本”决定，还受这些因素影响：

- 是否首次执行
- 是否命中磁盘缓存
- 是否命中 CPU cache
- 是否发生内存重新分配
- 操作系统调度
- Python 解释器状态
- OpenCV / NumPy 的内部线程调度
- 后台进程干扰

所以“同样代码 ≠ 每次同样耗时”。

------

### 6. 你的测试方式还不够稳定

你现在这样单次打印 10 次，**不适合做性能结论**。更规范的方式是：

#### 做预热

先跑几次，不计入统计：

```python
for _ in range(5):
    roi_filled, E = Third.encryption(img)
    roi_filled1 = Third.decryption(roi_filled, E)
```

#### 正式统计多次平均值

```python
import time
enc_times = []
dec_times = []

for _ in range(50):
    start = time.perf_counter()
    roi_filled, E = Third.encryption(img)
    enc_times.append(time.perf_counter() - start)

    start = time.perf_counter()
    roi_filled1 = Third.decryption(roi_filled, E)
    dec_times.append(time.perf_counter() - start)

print("enc avg:", sum(enc_times)/len(enc_times))
print("dec avg:", sum(dec_times)/len(dec_times))
print("enc min:", min(enc_times), "enc max:", max(enc_times))
print("dec min:", min(dec_times), "dec max:", max(dec_times))
```

#### 最好把 I/O 和算法分开测

先把图片读入内存，别每次都 `imread` / `imwrite`，否则你测到的是“算法 + 文件系统”。

------

### 7. 你这组数据最可能的解释

按你贴的结果，我会这样判断：

- **第 1 次明显偏大**：典型冷启动
- **后面 2~4ms 左右**：更接近真实单次算法耗时
- **出现 0.0**：计时精度/显示问题，不是真正 0 秒

也就是说，真正该关注的不是第一轮 `0.54s`，而是**预热后的稳定区间**，大概在几毫秒量级。

------

### 8. 一句话理解

你可以把它理解成：

> 第一次是在“搭舞台”，后面才是在“正式演出”。

------

如果你愿意，我可以直接按你这份 `AllTime.py` 帮你改成一个更标准的性能测试版本。

To further explore the coupling strength k on neuron firing, the iterative sequence and attractor phase diagram are shown in Fig. 4. It is understood from Fig. 4 that the SOM-Rulkov model undergoes period-2 firing, period-4 firing, chaotic firing, and chaotic firing, which highlights the richness of the dynamic behavior exhibited by the connection strength k on the neuron firing.



