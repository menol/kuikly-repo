# kuikly-repo

本仓库以 **git 子模块**形式托管在 HarmonyOS（鸿蒙）上使用的子项目。

## `realm-kotlin/` — Realm Kotlin（HarmonyOS / `ohosArm64` 移植版）

[`realm-kotlin/`](realm-kotlin/) 是一个 **git 子模块**，指向
[menol/realm-kotlin](https://github.com/menol/realm-kotlin) 的
`feat/harmonyos-ohos-support` 分支（pin 到 commit `f3663fbb`）。它在
[realm/realm-kotlin](https://github.com/realm/realm-kotlin) 基础上增加了 `ohosArm64`
目标，提供 **library-base（本地数据库，不含云同步 Sync）**。完整的
`ArkTS → NAPI → Kotlin/Native → realm-core C-API` 链路已在 HarmonyOS 设备/模拟器上
验证（建库、写入、读回、跨重启持久化、高级 `RealmObject` CRUD）。

### 拉取子模块（含嵌套的 realm-core）

realm-kotlin 自身又把 realm-core 作为**嵌套子模块**，所以务必用 `--recursive`：

```bash
# 新克隆
git clone --recursive https://github.com/menol/kuikly-repo.git

# 已克隆
git submodule update --init --recursive
```

层级关系：

```
kuikly-repo
└─ realm-kotlin              → menol/realm-kotlin   @ f3663fbb (feat/harmonyos-ohos-support)
   └─ packages/external/core → realm/realm-core     @ v14.12.0
```

### 鸿蒙构建

完整、设备验证过的构建 / 发布 / 消费流程见
[`realm-kotlin/tools/ohos/README.md`](https://github.com/menol/realm-kotlin/blob/feat/harmonyos-ohos-support/tools/ohos/README.md)。
简述（在 `realm-kotlin/` 内执行）：

```bash
# 1. 给 realm-core 打 musl robust-mutex 补丁
git -C packages/external/core apply ../../../tools/ohos/realm-core-ohos.patch

# 2.（可选）交叉编译 realm-core 静态库
cd packages
./gradlew :cinterop:capiOhosArm64 -PohosNdkHome=$OHOS_NDK_HOME

# 3. 构建 / 发布 ohosArm64 klib（需 KuiklyBase Kotlin 工具链）
REALM_BUILD_OHOS=1 ./gradlew \
  :cinterop:publishOhosArm64PublicationToMavenLocal \
  :library-base:publishOhosArm64PublicationToMavenLocal
```

> `ohosArm64` 目标需要 KuiklyBase 的 Kotlin/Native 工具链与 OpenHarmony native SDK
> （DevEco Studio）。前置条件、工具链开关（`REALM_BUILD_OHOS`）、vendored `kbson`、
> 以及 Kuikly app 如何消费已发布的 `-ohosarm64` 模块，详见
> `realm-kotlin/tools/ohos/README.md`。

### 更新子模块到 fork 最新

```bash
git submodule update --remote realm-kotlin
git add realm-kotlin && git commit -m "chore: bump realm-kotlin submodule"
```

### License

`realm-kotlin/` 沿用上游 Apache-2.0，见
[`realm-kotlin/LICENSE`](https://github.com/menol/realm-kotlin/blob/feat/harmonyos-ohos-support/LICENSE)。
