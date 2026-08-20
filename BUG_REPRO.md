# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一名 release_manager 被调整为 auditor，变更接口返回成功，但旧 token 仍保留发布权限，新角色权限反而无法使用。此次调查限定为复现和读码，目标仓库保持零改动；请记录角色变更前后的会话及两种授权结果，定位更新值在何处被丢弃，角色测试和运行配置沿用现状。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-27
- 仓库地址：https://github.com/vance1028/firmwareguard-27.git
- parent SHA：eea697f2682f012cd37d6c76757983e3e5f603d8

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-27.git bug-repro
cd bug-repro
git checkout --detach eea697f2682f012cd37d6c76757983e3e5f603d8
go test ./internal/service -run ^TestRoleChangeUpdatesAuthorization$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestRoleChangeUpdatesAuthorization$ -count=1
--- FAIL: TestRoleChangeUpdatesAuthorization (0.00s)
    firmware_control_contract_test.go:375: old role authentication err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.004s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestRoleChangeUpdatesAuthorization$ -count=1
--- FAIL: TestRoleChangeUpdatesAuthorization (0.01s)
    firmware_control_contract_test.go:375: old role authentication err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.198s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

验收这条诊断时，需要回答清楚：结论必须说明触发条件、具体符号中的错误行为，以及它如何造成可观察异常。证据应覆盖具体文件、具体符号、错误行为及其传导过程，并让实际运行现象、相关源码路径和定向复现与 TestRoleChangeUpdatesAuthorization 的现象一致；全程保证目标仓库代码、测试和配置零改动。
