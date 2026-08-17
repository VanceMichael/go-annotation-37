# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

遥测入库悄悄少了一半的帧，调用方那边什么错都没收到。

```
$ ./satctl telemetry ingest
{
  "submitted": 12,
  "ingested": 6,
  "not_ingested": 6,
  "reported": false,
  "corrupt_frames": ["FRAME-007"],
  "ok": false
}
错误: model: 遥测归档与明细不一致: 提交 12 帧, 入库 6 帧, 但入库过程未上报任何失败
$ echo $?
6
```

提交 12 帧只入库 6 帧，`reported` 却是 false —— 入库过程一个错误都没往外报。按 README，遇到第一帧校验失败时应当停止入库，并**通过返回值把这个失败上报给调用方**，错误链上要能用 errors.Is 判定出帧校验失败。现在只能靠事后比对数量才发现少了帧。

样例数据里 FRAME-007 是已知损坏帧，入库确实是在它那里停住的（前 6 帧都进去了）。所以「停在哪里」是对的，**唯独没有把失败交出来**。

`GET /api/telemetry/ingest` 也一样：本该返回 422，实际按成功返回。

对照现象：

- `telemetry ingest --clean`（只提交校验通过的帧）完全正常，12 帧里的 11 帧全部入库、退出码 0。
- 单帧校验本身是准的：对 FRAME-007 单独校验会返回帧校验和不符。
- 整批回滚的接口同样收不到错误，于是该回滚的批次被当成成功提交了。

帮我修好，让入库过程中的校验失败如实上报给调用方。已有测试跑一遍不要有回归。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-37
- 仓库地址：https://github.com/VanceMichael/go-annotation-37.git
- parent SHA：bc004b5f035c090b45494980c9685c1fe2216efa

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-37.git bug-repro
cd bug-repro
git checkout --detach bc004b5f035c090b45494980c9685c1fe2216efa
go test ./internal/telemetry/ ./internal/cli/ -run "TestIngestReportsChecksumFailure|TestIngestSurfacesErrorChain|TestIngestBatchReportsFailure|TestIngestAllOrNothingRollsBack|TestCLITelemetryIngestReportsFailure" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/telemetry/ ./internal/cli/ -run "TestIngestReportsChecksumFailure|TestIngestSurfacesErrorChain|TestIngestBatchReportsFailure|TestIngestAllOrNothingRollsBack|TestCLITelemetryIngestReportsFailure" -count=1
--- FAIL: TestIngestReportsChecksumFailure (0.00s)
    telemetry_test.go:39: 批次中含损坏帧时必须上报失败，实际返回 nil（已入库 6 帧）
--- FAIL: TestIngestSurfacesErrorChain (0.00s)
    telemetry_test.go:53: 错误链上应保留 ErrFrameChecksum, 得到 <nil>
--- FAIL: TestIngestBatchReportsFailure (0.00s)
    telemetry_test.go:76: 存在未入库帧时必须上报失败: {Submitted:12 Ingested:6 NotIngested:6 Reported:false Message:}
--- FAIL: TestIngestAllOrNothingRollsBack (0.00s)
    telemetry_test.go:99: 含损坏帧的批次必须上报失败，实际返回 nil（入库 6 帧）
FAIL
FAIL	satnet/internal/telemetry	0.135s
--- FAIL: TestCLITelemetryIngestReportsFailure (0.01s)
    app_test.go:111: 入库失败必须被上报: map[corrupt_frames:[FRAME-007] ingested:6 message: not_ingested:6 ok:false reported:false store_frames:6 submitted:12]
FAIL
FAIL	satnet/internal/cli	0.055s
FAIL

```

stderr：

```text
# os
unexpected fault address 0xeffff7d54870
fatal error: fault
[signal SIGSEGV: segmentation violation code=0x1 addr=0xeffff7d54870 pc=0x423fee]

goroutine 4 gp=0xc000006e00 m=10 mp=0xc000700008 [running]:
runtime.throw({0x73c469?, 0xc000055008?})
	runtime/panic.go:1023 +0x5c fp=0xc00004ff18 sp=0xc00004fee8 pc=0x4375fc
runtime.sigpanic()
	runtime/signal_unix.go:895 +0x285 fp=0xc00004ff78 sp=0xc00004ff18 pc=0x44f225
runtime.(*scavengerState).run(0x96ee60)
	runtime/mgcscavenge.go:602 +0x8e fp=0xc00004ffa8 sp=0xc00004ff78 pc=0x423fee
runtime.bgscavenge(0xc00006e000)
	runtime/mgcscavenge.go:656 +0x48 fp=0xc00004ffc8 sp=0xc00004ffa8 pc=0x424168
runtime.gcenable.gowrap2()
	runtime/mgc.go:204 +0x25 fp=0xc00004ffe0 sp=0xc00004ffc8 pc=0x41acc5
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004ffe8 sp=0xc00004ffe0 pc=0x46af41
created by runtime.gcenable in goroutine 1
	runtime/mgc.go:204 +0xa5

goroutine 1 gp=0xc0000061c0 m=nil [runnable]:
runtime.asyncPreempt2()
	runtime/preempt.go:307 +0x39 fp=0xc0007cc440 sp=0xc0007cc420 pc=0x438c19
runtime.asyncPreempt()
	runtime/preempt_amd64.s:53 +0xdb fp=0xc0007cc5c8 sp=0xc0007cc440 pc=0x46c47b
go/internal/gcimporter.(*pkgReader).objIdx(0xc000548000, 0x2f)
	go/internal/gcimporter/ureader.go:462 +0xa49 fp=0xc0007cc860 sp=0xc0007cc5c8 pc=0x654129
go/internal/gcimporter.readUnifiedPackage(0xc0000ae100, 0x0, 0xc0003beed0, {0x1, 0x0, {0xc000094560, 0x7}, {0xc00078456c, 0x1fb83}, {0xc000536000, ...}, ...})
	go/internal/gcimporter/ureader.go:73 +0x42c fp=0xc0007ccb40 sp=0xc0007cc860 pc=0x65160c
go/internal/gcimporter.Import(0xc0000ae100, 0xc0003beed0, {0xc000094560, 0x7}, {0x0?, 0x9d0e00?}, 0xc0003b6d50?)
	go/internal/gcimporter/gcimporter.go:240 +0x88a fp=0xc0007cce30 sp=0xc0007ccb40 pc=0x64bf2a
go/importer.(*gcimports).ImportFrom(0x0?, {0xc000094560?, 0xc00009cd90?}, {0x0?, 0xc00009cd88?}, 0x40ab3a?)
	go/importer/importer.go:102 +0x3f fp=0xc0007cce78 sp=0xc0007cce30 pc=0x65821f
go/importer.(*gcimports).Import(0x6ed980?, {0xc000094560?, 0xc000094805?})
	go/importer/importer.go:95 +0x1f fp=0xc0007cceb8 sp=0xc0007cce78 pc=0x65819f
cmd/vendor/golang.org/x/tools/go/analysis/unitchecker.init.func1.2({0xc000094805?, 0xc000227ce0?})
	cmd/vendor/golang.org/x/tools/go/analysis/unitchecker/unitchecker.go:212 +0x67 fp=0xc0007ccf10 sp=0xc0007cceb8 pc=0x66f307
cmd/vendor/golang.org/x/tools/go/analysis/unitchecker.importerFunc.Import(0x95fb60?, {0xc000094805?, 0xc0000f5030?})
	cmd/vendor/golang.org/x/tools/go/analysis/unitchecker/unitchecker.go:441 +0x22 fp=0xc0007ccf30 sp=0xc0007ccf10 pc=0x671d42
go/types.(*Checker).importPackage(0xc0003a4600, {0x7b63c0, 0xc0000b4580}, {0xc000094805, 0x7}, {0xc0000a20c0, 0x14})
	go/types/resolver.go:163 +0x5fb fp=0xc0007cd060 sp=0xc0007ccf30 pc=0x60e2bb
go/types.(*Checker).collectObjects.func1({0x7b6540?, 0xc0000a6bd0})
	go/types/resolver.go:267 +0x125 fp=0xc0007cd450 sp=0xc0007cd060 pc=0x60f3e5
go/types.(*Checker).walkDecl(0xc0003a4600, {0x7b80a8?, 0xc0000ae440}, 0xc0007cd930)
	go/types/decl.go:412 +0x2e7 fp=0xc0007cd628 sp=0xc0007cd450 pc=0x5def47
go/types.(*Checker).walkDecls(...)
	go/types/decl.go:399
go/types.(*Checker).collectObjects(0xc0003a4600)
	go/types/resolver.go:254 +0xe2f fp=0xc0007cda08 sp=0xc0007cd628 pc=0x60f24f
go/types.(*Checker).checkFiles(0xc0003a4600, {0xc0003a4200, 0x24, 0x40})
	go/types/check.go:405 +0x17c fp=0xc0007cda98 sp=0xc0007cda08 pc=0x5d5c5c
go/types.(*Checker).Files(...)
	go/types/check.go:372
go/types.(*Config).Check(0xc00025fc20, {0xc0000944be?, 0xc000012067?}, 0xc0000ae100, {0xc0003a4200, 0x24, 0x40}, 0xc00025fc80)
	go/types/api.go:458 +0x79 fp=0xc0007cdad0 sp=0xc0007cda98 pc=0x5bf599
cmd/vendor/golang.org/x/tools/go/analysis/unitchecker.run(0xc0000ae100, 0xc0001ee0e0, {0xc0001d3100, 0x1e, 0x10?})
	cmd/vendor/golang.org/x/tools/go/analysis/unitchecker/unitchecker.go:267 +0x40b fp=0xc0007cdc48 sp=0xc0007cdad0 pc=0x67052b
cmd/vendor/golang.org/x/tools/go/analysis/unitchecker.Run({0x7ffffffffd01?, 0x20?}, {0xc0001d3100, 0x1e, 0x20})
	cmd/vendor/golang.org/x/tools/go/analysis/unitchecker/unitchecker.go:132 +0xc8 fp=0xc0007cde58 sp=0xc0007cdc48 pc=0x66fb28
cmd/vendor/golang.org/x/tools/go/analysis/unitchecker.Main({0xc0001d2c00, 0x20, 0x20})
	cmd/vendor/golang.org/x/tools/go/analysis/unitchecker/unitchecker.go:119 +0x337 fp=0xc0007cdf08 sp=0xc0007cde58 pc=0x66f997
main.main()
	cmd/vet/main.go:49 +0x45c fp=0xc0007cdf50 sp=0xc0007cdf08 pc=0x6c083c
runtime.main()
	runtime/proc.go:271 +0x29d fp=0xc0007cdfe0 sp=0xc0007cdf50 pc=0x43a0bd
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc0007cdfe8 sp=0xc0007cdfe0 pc=0x46af41

goroutine 2 gp=0xc000006700 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00004efa8 sp=0xc00004ef88 pc=0x43a4ee
runtime.goparkunlock(...)
	runtime/proc.go:408
runtime.forcegchelper()
	runtime/proc.go:326 +0xb3 fp=0xc00004efe0 sp=0xc00004efa8 pc=0x43a373
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004efe8 sp=0xc00004efe0 pc=0x46af41
created by runtime.init.6 in goroutine 1
	runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000006c40 m=nil [GC sweep wait]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00004f780 sp=0xc00004f760 pc=0x43a4ee
runtime.goparkunlock(...)
	runtime/proc.go:408
runtime.bgsweep(0xc00006e000)
	runtime/mgcsweep.go:278 +0x94 fp=0xc00004f7c8 sp=0xc00004f780 pc=0x4261d4
runtime.gcenable.gowrap1()
	runtime/mgc.go:203 +0x25 fp=0xc00004f7e0 sp=0xc00004f7c8 pc=0x41ad25
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004f7e8 sp=0xc00004f7e0 pc=0x46af41
created by runtime.gcenable in goroutine 1
	runtime/mgc.go:203 +0x66

goroutine 5 gp=0xc000007340 m=nil [finalizer wait]:
runtime.gopark(0x7fffff7c86a8?, 0xc000022030?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00004e620 sp=0xc00004e600 pc=0x43a4ee
runtime.runfinq()
	runtime/mfinal.go:194 +0x107 fp=0xc00004e7e0 sp=0xc00004e620 pc=0x419d67
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004e7e8 sp=0xc00004e7e0 pc=0x46af41
created by runtime.createfing in goroutine 1
	runtime/mfinal.go:164 +0x3d

goroutine 6 gp=0xc000007500 m=nil [GC worker (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc000050750 sp=0xc000050730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc0000507e0 sp=0xc000050750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc0000507e8 sp=0xc0000507e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 17 gp=0xc000082380 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5e01e252?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00004a750 sp=0xc00004a730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc00004a7e0 sp=0xc00004a750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004a7e8 sp=0xc00004a7e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 33 gp=0xc000526000 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5ded79b6?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00052c750 sp=0xc00052c730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc00052c7e0 sp=0xc00052c750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00052c7e8 sp=0xc00052c7e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 18 gp=0xc000082540 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5e02a1e4?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00004af50 sp=0xc00004af30 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc00004afe0 sp=0xc00004af50 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004afe8 sp=0xc00004afe0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 19 gp=0xc000082700 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5df94f02?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc00004b750 sp=0xc00004b730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc00004b7e0 sp=0xc00004b750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004b7e8 sp=0xc00004b7e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 20 gp=0xc0000828c0 m=4 mp=0xc000080008 [GC mark termination]:
runtime.systemstack_switch()
	runtime/asm_amd64.s:474 +0x8 fp=0xc00004bec0 sp=0xc00004beb0 pc=0x4690a8
runtime.forEachP(...)
	runtime/proc.go:1895
runtime.gcMarkDone()
	runtime/mgc.go:827 +0x152 fp=0xc00004bf50 sp=0xc00004bec0 pc=0x41b712
runtime.gcBgMarkWorker()
	runtime/mgc.go:1446 +0x345 fp=0xc00004bfe0 sp=0xc00004bf50 pc=0x41ce65
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc00004bfe8 sp=0xc00004bfe0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 49 gp=0xc000580000 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5ded1bf6?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc000528750 sp=0xc000528730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc0005287e0 sp=0xc000528750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc0005287e8 sp=0xc0005287e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 65 gp=0xc000102380 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5dfec207?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc000110750 sp=0xc000110730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc0001107e0 sp=0xc000110750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc0001107e8 sp=0xc0001107e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 50 gp=0xc0005808c0 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5e0f6ebf?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc000528f50 sp=0xc000528f30 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc000528fe0 sp=0xc000528f50 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc000528fe8 sp=0xc000528fe0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

goroutine 51 gp=0xc000580a80 m=nil [GC worker (idle)]:
runtime.gopark(0x560d5dc910e9?, 0x0?, 0x0?, 0x0?, 0x0?)
	runtime/proc.go:402 +0xce fp=0xc000529750 sp=0xc000529730 pc=0x43a4ee
runtime.gcBgMarkWorker()
	runtime/mgc.go:1310 +0xe5 fp=0xc0005297e0 sp=0xc000529750 pc=0x41cc05
runtime.goexit({})
	runtime/asm_amd64.s:1695 +0x1 fp=0xc0005297e8 sp=0xc0005297e0 pc=0x46af41
created by runtime.gcBgMarkStartWorkers in goroutine 1
	runtime/mgc.go:1234 +0x1c

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/telemetry/ ./internal/cli/ -run "TestIngestReportsChecksumFailure|TestIngestSurfacesErrorChain|TestIngestBatchReportsFailure|TestIngestAllOrNothingRollsBack|TestCLITelemetryIngestReportsFailure" -count=1
--- FAIL: TestIngestReportsChecksumFailure (0.00s)
    telemetry_test.go:39: 批次中含损坏帧时必须上报失败，实际返回 nil（已入库 6 帧）
--- FAIL: TestIngestSurfacesErrorChain (0.00s)
    telemetry_test.go:53: 错误链上应保留 ErrFrameChecksum, 得到 <nil>
--- FAIL: TestIngestBatchReportsFailure (0.00s)
    telemetry_test.go:76: 存在未入库帧时必须上报失败: {Submitted:12 Ingested:6 NotIngested:6 Reported:false Message:}
--- FAIL: TestIngestAllOrNothingRollsBack (0.00s)
    telemetry_test.go:99: 含损坏帧的批次必须上报失败，实际返回 nil（入库 6 帧）
FAIL
FAIL	satnet/internal/telemetry	0.005s
--- FAIL: TestCLITelemetryIngestReportsFailure (0.00s)
    app_test.go:111: 入库失败必须被上报: map[corrupt_frames:[FRAME-007] ingested:6 message: not_ingested:6 ok:false reported:false store_frames:6 submitted:12]
FAIL
FAIL	satnet/internal/cli	0.003s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试与全量回归在 linux/amd64、linux/arm64 双架构下均通过。
批次中存在校验失败的帧时返回非 nil 错误，可通过 errors.Is 判定为 model.ErrFrameChecksum，错误信息包含失败帧编号。
返回的入库帧数等于失败前已入库的数量，且与台账实际增量一致。
整批回滚接口在失败时返回错误且入库数为 0，台账恢复到调用前的帧数。
CLI 退出码为 6 且输出 "reported": true，HTTP 侧返回 422；全部校验通过的批次仍返回 nil 错误、退出码 0。
