# Android Jazzer 普通 Java Fuzz 复现要点

本文记录在已 root 的 Pixel 4 上先跑通普通 Java fuzz 的完整流程。当前复现目标不是 native/ASan/HWASan，而是先用 `--android_init_options=use_none` 跑通 Jazzer 主循环和 Java crash 报告。

## 1. 当前环境

主机路径：

```bash
cd /home/tsn/Downloads/android_jazzer
```

Android SDK/NDK：

```bash
export ANDROID_HOME=/home/tsn/android-serial/android-sdk
export ANDROID_NDK_HOME=/home/tsn/android-serial/android-sdk/ndk-bundle
export PATH=/home/tsn/.local/bin:$ANDROID_HOME/platform-tools:$PATH
```

设备：

```bash
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.cpu.abi
adb shell su -c id
```

本次设备为 Pixel 4，Android 10，SDK 29，`arm64-v8a`，root 正常。

## 2. 构建工具

仓库里的 `.bazelversion` 指向一个 Bazel unreleased commit，Bazelisk 可能下载失败。本次使用本地 Bazel 6.4.0：

```bash
/home/tsn/.local/bin/bazel-6.4.0 --version
```

NDK 使用 `22.1.7171670`。如果 Bazel 报 build-tools 太旧，需要安装 Android build-tools 30 和 platform 30：

```bash
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager \
  "build-tools;30.0.3" \
  "platforms;android-30"
```

## 3. 必要补丁

为了在当前环境里构建并在 Android 10 的 Pixel 4 上跑起来，保留以下补丁点。

### 3.1 修正 toolchain archive

文件：`WORKSPACE.bazel`

```python
http_archive(
    name = "com_grail_bazel_toolchain",
    sha256 = "a0a45349bf5d57bbefe2669225cda802c5d9ab8ea412a5e683f52bdcf3f16c65",
    strip_prefix = "toolchains_llvm-0.6.3",
    urls = ["https://github.com/grailbio/bazel-toolchain/archive/refs/tags/0.6.3.tar.gz"],
)
```

原因：当前 GitHub archive 解包目录/校验值与仓库原配置不一致。

### 3.2 固定 NDK API level

文件：`third_party/android/android_configure.bzl`

```python
android_ndk_repository(
    name="androidndk",
    api_level=30,
    path={ndk_home},
)
```

原因：NDK 22 没有 API 31 的 crt 对象，默认 API 31 会导致 `crtbegin_so.o` 等文件找不到。

### 3.3 Android launcher 导出信号处理符号

文件：`launcher/jazzer_main.cpp`

```cpp
#if defined(__ANDROID__)
extern "C" __attribute__((visibility("default"))) void
AddSpecialSignalHandlerFn() {}
#endif
```

文件：`launcher/BUILD.bazel`

```python
linkopts = select({
    "@platforms//os:android": ["-Wl,--export-dynamic"],
    "//conditions:default": [],
}),
```

原因：Android 上手动创建 ART VM 时，`libsigchain.so` 会查找 `AddSpecialSignalHandlerFn`。如果没有导出，会在 `JNI_CreateJavaVM` 附近 abort。

### 3.4 Android standalone 包带上 runtime 类

文件：`src/main/java/com/code_intelligence/jazzer/android/BUILD.bazel`

```python
android_library(
    name = "jazzer_standalone_library",
    exports = [
        "//deploy:jazzer-api-lib",
        "//src/main/java/com/code_intelligence/jazzer:jazzer_import",
        "//src/main/java/com/code_intelligence/jazzer/runtime:runtime",
        "//src/main/java/com/code_intelligence/jazzer/utils:unsafe_provider",
    ],
)
```

原因：普通 `use_none` 路径不安装 Android agent/bootstrap，但 `FuzzTargetRunner` 仍会用到 `UnsafeProvider` 和 `JazzerInternal` 等 runtime 类。如果不加入 standalone 包，会出现：

```text
java.lang.NoClassDefFoundError: com/code_intelligence/jazzer/utils/UnsafeProvider
java.lang.NoClassDefFoundError: com/code_intelligence/jazzer/runtime/JazzerInternal
```

## 4. 构建 Android Jazzer

构建命令：

```bash
cd /home/tsn/Downloads/android_jazzer

export ANDROID_HOME=/home/tsn/android-serial/android-sdk
export ANDROID_NDK_HOME=/home/tsn/android-serial/android-sdk/ndk-bundle
export PATH=/home/tsn/.local/bin:$ANDROID_HOME/platform-tools:$PATH

/home/tsn/.local/bin/bazel-6.4.0 build \
  --repo_env=CC=/usr/bin/gcc \
  --linkopt=-L$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/aarch64-linux-android/lib64 \
  --platforms=//:android_arm64 \
  --config=android_arm \
  //launcher/android:jazzer_android
```

要点：

- `--repo_env=CC=/usr/bin/gcc`：当前主机没有 clang，仓库默认 `CC=clang` 会失败。
- `--linkopt=-L.../aarch64-linux-android/lib64`：让 linker 找到 NDK 的 `libatomic.a`。
- 不要直接用仓库根目录的 `bazel-bin` symlink 找 Android 产物，它指向 host `k8-opt`。Android 产物在 `android-k8-opt` 下。

产物路径：

```bash
ANDROID_BIN=$(/home/tsn/.local/bin/bazel-6.4.0 info output_path)/android-k8-opt/bin

ls -l $ANDROID_BIN/launcher/jazzer_single_arch
ls -l $ANDROID_BIN/src/main/java/com/code_intelligence/jazzer/android/jazzer_standalone_android.apk
```

确认 standalone 包包含关键类：

```bash
zipinfo -1 \
  $ANDROID_BIN/src/main/java/com/code_intelligence/jazzer/android/jazzer_standalone_android_deploy.jar \
  | rg 'UnsafeProvider|JazzerInternal|FuzzTargetRunnerNatives|FuzzTargetRunner.class'
```

预期能看到：

```text
com/code_intelligence/jazzer/driver/FuzzTargetRunner.class
com/code_intelligence/jazzer/runtime/JazzerInternal.class
com/code_intelligence/jazzer/runtime/FuzzTargetRunnerNatives.class
com/code_intelligence/jazzer/utils/UnsafeProvider.class
```

## 5. 编写普通 Java fuzz target

Android fuzz target 必须用 `FuzzedDataProvider`，不能用 `byte[]`。如果写 `byte[]`，会报：

```text
ERROR: Android fuzz targets must use com.code_intelligence.jazzer.api.FuzzedDataProvider
```

创建最小 target：

```bash
mkdir -p /tmp/android_jazzer_repro/classes

cat >/tmp/android_jazzer_repro/SimpleFuzzer.java <<'EOF'
package com.example;

import com.code_intelligence.jazzer.api.FuzzedDataProvider;

public class SimpleFuzzer {
  public static void fuzzerTestOneInput(FuzzedDataProvider data) {
    byte[] bytes = data.consumeRemainingAsBytes();
    if (bytes.length >= 3 && bytes[0] == 'J' && bytes[1] == 'A' && bytes[2] == 'Z') {
      throw new RuntimeException("android_jazzer_minimal_crash");
    }
  }
}
EOF
```

编译并 dex 化：

```bash
API_JAR=$ANDROID_BIN/src/main/java/com/code_intelligence/jazzer/api/libapi.jar

rm -rf /tmp/android_jazzer_repro/classes
mkdir -p /tmp/android_jazzer_repro/classes

javac -source 8 -target 8 \
  -cp $API_JAR \
  -d /tmp/android_jazzer_repro/classes \
  /tmp/android_jazzer_repro/SimpleFuzzer.java

rm -f /tmp/android_jazzer_repro/fuzz_target.jar

$ANDROID_HOME/build-tools/30.0.3/d8 \
  --min-api 26 \
  --classpath $API_JAR \
  --output /tmp/android_jazzer_repro/fuzz_target.jar \
  /tmp/android_jazzer_repro/classes/com/example/SimpleFuzzer.class

unzip -l /tmp/android_jazzer_repro/fuzz_target.jar
```

## 6. 推送到 Pixel 4

使用 `/data/local/tmp/android_jazzer`。本次不使用 `/data/fuzz`，因为设备上对 `/data/fuzz` chmod 会失败。

```bash
adb shell 'mkdir -p /data/local/tmp/android_jazzer'

adb push \
  $ANDROID_BIN/launcher/jazzer_single_arch \
  /data/local/tmp/android_jazzer/jazzer

adb push \
  $ANDROID_BIN/src/main/java/com/code_intelligence/jazzer/android/jazzer_standalone_android.apk \
  /data/local/tmp/android_jazzer/jazzer_standalone_android.apk

adb push \
  /tmp/android_jazzer_repro/fuzz_target.jar \
  /data/local/tmp/android_jazzer/fuzz_target.jar

adb shell chmod 755 /data/local/tmp/android_jazzer/jazzer
adb shell 'ls -l /data/local/tmp/android_jazzer'
```

可选校验：

```bash
md5sum \
  $ANDROID_BIN/launcher/jazzer_single_arch \
  $ANDROID_BIN/src/main/java/com/code_intelligence/jazzer/android/jazzer_standalone_android.apk

adb shell 'md5sum /data/local/tmp/android_jazzer/jazzer /data/local/tmp/android_jazzer/jazzer_standalone_android.apk'
```

## 7. 跑普通 Java fuzz

运行命令：

```bash
adb shell 'cd /data/local/tmp/android_jazzer && LD_LIBRARY_PATH=/data/local/tmp/android_jazzer:/apex/com.android.runtime/lib64:/system/lib64 ./jazzer --agent_path=/data/local/tmp/android_jazzer/jazzer_standalone_android.apk --cp=/data/local/tmp/android_jazzer/fuzz_target.jar --target_class=com.example.SimpleFuzzer --android_init_options=use_none -runs=100000'
```

本次跑通输出关键行：

```text
Loading Android libraries
Starting Art VM
WARN: Android Runtime (ART) is not being initialized for this fuzzer.
#100000 DONE   corp: 1/1b lim: 994 exec/s: 0 rss: 105Mb
Done 100000 runs in 0 second(s)
```

说明：

- `WARN: Android Runtime (ART) is not being initialized for this fuzzer.` 是预期行为，因为我们显式使用 `--android_init_options=use_none`。
- 当前是普通 Java fuzz 路径，没有开 `--asan`、`--hwasan`、`--ubsan`。
- `use_none` 路径下没有完整 coverage instrumentation，复杂条件不一定会自动学出来。先确认主循环能跑完，再用 seed 验证 crash 报告。

## 8. 验证 Java crash 报告

创建包含触发条件的 seed：

```bash
printf 'JAZ' > /tmp/android_jazzer_repro/jaz_seed
adb shell 'mkdir -p /data/local/tmp/android_jazzer/corpus'
adb push /tmp/android_jazzer_repro/jaz_seed /data/local/tmp/android_jazzer/corpus/jaz_seed
```

运行 seed：

```bash
adb shell 'cd /data/local/tmp/android_jazzer && LD_LIBRARY_PATH=/data/local/tmp/android_jazzer:/apex/com.android.runtime/lib64:/system/lib64 ./jazzer --agent_path=/data/local/tmp/android_jazzer/jazzer_standalone_android.apk --cp=/data/local/tmp/android_jazzer/fuzz_target.jar --target_class=com.example.SimpleFuzzer --android_init_options=use_none -runs=1 corpus'
```

本次预期输出：

```text
== Java Exception: java.lang.RuntimeException: android_jazzer_minimal_crash
	at com.example.SimpleFuzzer.fuzzerTestOneInput(SimpleFuzzer.java:9)
DEDUP_TOKEN: 74d8c88040aa56b9
== libFuzzer crashing input ==
0x4a,0x41,0x5a,
JAZ
artifact_prefix='./'; Test unit written to ./crash-d56397f128815f6bf2992cb8bb109b905daa56a1
Base64: SkFa
reproducer_path='.'; Java reproducer written to ./Crash_d56397f128815f6bf2992cb8bb109b905daa56a1.java
```

这说明普通 Java fuzz 的 crash 报告链路已经跑通。

## 9. 常见问题

### 9.1 Bazelisk 下载 `.bazelversion` 失败

现象：Bazelisk 尝试下载一个 unreleased commit，失败。

处理：直接使用本地 Bazel 6.4.0：

```bash
/home/tsn/.local/bin/bazel-6.4.0 build ...
```

### 9.2 缺少 Android build-tools 30

现象：Bazel 分析 Android target 时提示 build-tools 版本不满足。

处理：

```bash
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "build-tools;30.0.3" "platforms;android-30"
```

### 9.3 找不到 NDK API 31 crt 文件

现象：link 时报 `crtbegin_so.o` 或类似文件找不到。

处理：在 `third_party/android/android_configure.bzl` 的 `android_ndk_repository` 里加 `api_level=30`。

### 9.4 找不到 `-latomic`

现象：linker 报 `unable to find library -latomic`。

处理：构建时加：

```bash
--linkopt=-L$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/aarch64-linux-android/lib64
```

### 9.5 启动后直接 `Aborted`

现象：输出到 `Starting Art VM` 后 abort。logcat 里能看到 `libsigchain.so`、`AddSpecialSignalHandlerFn`、`JNI_CreateJavaVM`。

处理：给 Android launcher 加：

```cpp
extern "C" __attribute__((visibility("default"))) void
AddSpecialSignalHandlerFn() {}
```

并在 `cc_binary(name = "jazzer_single_arch")` 里加：

```python
linkopts = select({
    "@platforms//os:android": ["-Wl,--export-dynamic"],
    "//conditions:default": [],
}),
```

### 9.6 `NoClassDefFoundError: UnsafeProvider` 或 `JazzerInternal`

现象：

```text
java.lang.NoClassDefFoundError: com/code_intelligence/jazzer/utils/UnsafeProvider
java.lang.NoClassDefFoundError: com/code_intelligence/jazzer/runtime/JazzerInternal
```

处理：在 Android standalone library 里导出：

```python
"//src/main/java/com/code_intelligence/jazzer/runtime:runtime",
"//src/main/java/com/code_intelligence/jazzer/utils:unsafe_provider",
```

### 9.7 `byte[]` target 在 Android 上不支持

现象：

```text
ERROR: Android fuzz targets must use com.code_intelligence.jazzer.api.FuzzedDataProvider
```

处理：target 写成：

```java
public static void fuzzerTestOneInput(FuzzedDataProvider data) {
  byte[] bytes = data.consumeRemainingAsBytes();
}
```

### 9.8 100000 次跑完但没有触发 `JAZ`

这是正常的。本流程用的是 `use_none`，没有完整 coverage instrumentation，复杂条件不一定自动学出来。用 seed 验证 crash 报告即可。

## 10. 快速复跑命令汇总

```bash
cd /home/tsn/Downloads/android_jazzer

export ANDROID_HOME=/home/tsn/android-serial/android-sdk
export ANDROID_NDK_HOME=/home/tsn/android-serial/android-sdk/ndk-bundle
export PATH=/home/tsn/.local/bin:$ANDROID_HOME/platform-tools:$PATH
export ANDROID_BIN=$(/home/tsn/.local/bin/bazel-6.4.0 info output_path)/android-k8-opt/bin

/home/tsn/.local/bin/bazel-6.4.0 build \
  --repo_env=CC=/usr/bin/gcc \
  --linkopt=-L$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/aarch64-linux-android/lib64 \
  --platforms=//:android_arm64 \
  --config=android_arm \
  //launcher/android:jazzer_android

adb shell 'mkdir -p /data/local/tmp/android_jazzer'
adb push $ANDROID_BIN/launcher/jazzer_single_arch /data/local/tmp/android_jazzer/jazzer
adb push $ANDROID_BIN/src/main/java/com/code_intelligence/jazzer/android/jazzer_standalone_android.apk /data/local/tmp/android_jazzer/jazzer_standalone_android.apk
adb push /tmp/android_jazzer_repro/fuzz_target.jar /data/local/tmp/android_jazzer/fuzz_target.jar
adb shell chmod 755 /data/local/tmp/android_jazzer/jazzer

adb shell 'cd /data/local/tmp/android_jazzer && LD_LIBRARY_PATH=/data/local/tmp/android_jazzer:/apex/com.android.runtime/lib64:/system/lib64 ./jazzer --agent_path=/data/local/tmp/android_jazzer/jazzer_standalone_android.apk --cp=/data/local/tmp/android_jazzer/fuzz_target.jar --target_class=com.example.SimpleFuzzer --android_init_options=use_none -runs=100000'
```
