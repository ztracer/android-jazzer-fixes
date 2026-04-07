# 普通 Java Fuzz 本次运行输出总结

本文记录本次在 Pixel 4 上运行 Android Jazzer 普通 Java fuzz 的输出和结论。

## 1. 普通 fuzz 主循环

运行命令：

```bash
adb shell 'cd /data/local/tmp/android_jazzer && LD_LIBRARY_PATH=/data/local/tmp/android_jazzer:/apex/com.android.runtime/lib64:/system/lib64 ./jazzer --agent_path=/data/local/tmp/android_jazzer/jazzer_standalone_android.apk --cp=/data/local/tmp/android_jazzer/fuzz_target.jar --target_class=com.example.SimpleFuzzer --android_init_options=use_none -runs=100000'
```

关键输出：

```text
Loading Android libraries
Starting Art VM
WARN: Android Runtime (ART) is not being initialized for this fuzzer.
INFO: found LLVMFuzzerCustomMutator (0x78eb24a5a4). Disabling -len_control by default.
INFO: libFuzzer ignores flags that start with '--'
INFO: Running with entropic power schedule (0xFF, 100).
INFO: Seed: 3543044769
INFO: Loaded 1 modules   (512 inline 8-bit counters): 512 [0x78f64a3800, 0x78f64a3a00),
INFO: Loaded 1 PC tables (512 PCs): 512 [0x7988ef9000,0x7988efb000),
INFO: -max_len is not provided; libFuzzer will not generate inputs larger than 4096 bytes
INFO: A corpus is not provided, starting from an empty corpus
#2	INITED exec/s: 0 rss: 104Mb
WARNING: no interesting inputs were found so far. Is the code instrumented for coverage?
This may also happen if the target rejected all inputs we tried so far
#100000	DONE   corp: 1/1b lim: 994 exec/s: 0 rss: 105Mb
Done 100000 runs in 0 second(s)
```

结论：

- Android launcher 已经能正常加载 Android libraries。
- ART VM 已经能正常启动，没有再在 `JNI_CreateJavaVM` 阶段 abort。
- `--android_init_options=use_none` 路径能正常运行，这是本次目标的普通 Java fuzz 模式。
- Jazzer 成功加载了 `com.example.SimpleFuzzer`。
- libFuzzer 主循环完整执行了 `100000` 次。
- 没有再出现 `UnsafeProvider`、`JazzerInternal`、`byte[] target` 等错误。

关于 warning：

```text
WARNING: no interesting inputs were found so far. Is the code instrumented for coverage?
```

这是当前 `use_none` 普通 Java fuzz 路径下的预期现象。这个模式没有完整 coverage instrumentation，所以 fuzzing 主循环能跑通，但不一定能自动学到 `JAZ` 这种多字节分支条件。

## 2. 使用 seed 验证 Java crash 报告

创建并推送 seed：

```bash
printf 'JAZ' > /tmp/android_jazzer_repro/jaz_seed
adb shell 'mkdir -p /data/local/tmp/android_jazzer/corpus'
adb push /tmp/android_jazzer_repro/jaz_seed /data/local/tmp/android_jazzer/corpus/jaz_seed
```

运行命令：

```bash
adb shell 'cd /data/local/tmp/android_jazzer && LD_LIBRARY_PATH=/data/local/tmp/android_jazzer:/apex/com.android.runtime/lib64:/system/lib64 ./jazzer --agent_path=/data/local/tmp/android_jazzer/jazzer_standalone_android.apk --cp=/data/local/tmp/android_jazzer/fuzz_target.jar --target_class=com.example.SimpleFuzzer --android_init_options=use_none -runs=1 corpus'
```

关键输出：

```text
Loading Android libraries
Starting Art VM
WARN: Android Runtime (ART) is not being initialized for this fuzzer.
INFO: using inputs from: corpus
INFO: found LLVMFuzzerCustomMutator (0x7be0bb95a4). Disabling -len_control by default.
INFO: libFuzzer ignores flags that start with '--'
INFO: Running with entropic power schedule (0xFF, 100).
INFO: Seed: 2149560046
INFO: Loaded 1 modules   (512 inline 8-bit counters): 512 [0x7bebeb1680, 0x7bebeb1880),
INFO: Loaded 1 PC tables (512 PCs): 512 [0x7c7e8f9000,0x7c7e8fb000),
INFO:        1 files found in corpus
INFO: -max_len is not provided; libFuzzer will not generate inputs larger than 4096 bytes
INFO: seed corpus: files: 1 min: 3b max: 3b total: 3b rss: 104Mb

== Java Exception: java.lang.RuntimeException: android_jazzer_minimal_crash
	at com.example.SimpleFuzzer.fuzzerTestOneInput(SimpleFuzzer.java:9)
DEDUP_TOKEN: 74d8c88040aa56b9
== libFuzzer crashing input ==
MS: 0 ; base unit: 0000000000000000000000000000000000000000
0x4a,0x41,0x5a,
JAZ
artifact_prefix='./'; Test unit written to ./crash-d56397f128815f6bf2992cb8bb109b905daa56a1
Base64: SkFa
reproducer_path='.'; Java reproducer written to ./Crash_d56397f128815f6bf2992cb8bb109b905daa56a1.java
```

结论：

- seed corpus 被正常读取：`1 files found in corpus`。
- 输入 `JAZ` 成功触发 Java 异常。
- Jazzer 正确报告了异常类型：`java.lang.RuntimeException`。
- 崩溃位置正确指向 `SimpleFuzzer.java:9`。
- libFuzzer 正确打印了 crashing input：`JAZ`。
- crash artifact 已生成：`crash-d56397f128815f6bf2992cb8bb109b905daa56a1`。
- Java reproducer 已生成：`Crash_d56397f128815f6bf2992cb8bb109b905daa56a1.java`。

## 3. 本次已解决的问题

本次 run 过程中已经绕过或修复以下问题：

- ART 启动阶段 `libsigchain.so` 查找 `AddSpecialSignalHandlerFn` 导致 abort。
- `UnsafeProvider` 没有被打进 Android standalone 包导致 `NoClassDefFoundError`。
- `JazzerInternal` 没有被打进 Android standalone 包导致 `NoClassDefFoundError`。
- Android fuzz target 使用 `byte[]` 入参导致 Jazzer 拒绝运行。
- Pixel 4 上 `/data/fuzz` 权限不方便，改用 `/data/local/tmp/android_jazzer`。

## 4. 总体结论

本次普通 Java fuzz 已经跑通：

- 构建产物能在 Pixel 4 上启动。
- ART VM 能正常创建。
- Java fuzz target 能正常加载。
- `FuzzedDataProvider` target 能完整执行 fuzz 主循环。
- `100000` 次普通 fuzz run 成功完成。
- 使用 seed 可以稳定触发并报告 Java crash。

下一步如果要继续深入，可以再做 coverage instrumentation、hooks、或 native sanitizer fuzz。但本次“普通 Java fuzz 先跑通”的目标已经完成。
