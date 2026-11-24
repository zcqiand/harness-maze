# impl — 被测模块运行槽位

生成轮（codex exec）的产出实现落 `evidence/run-rN.json` 与 `_work/runs/rN/impl-snapshot/`；
本目录保留空槽位说明，正式区不混放过程件。轮工作目录在 %TEMP%/ch09maze/impl-rN（runner 默认清理，
--keep 保留）。fixture/（判绿达标实现）与 template-min/（判红模板）是自测专用件，绝不入轮
（runner prepare_workdir 有防答案泄漏检查）。
