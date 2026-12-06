# B3 监控实验复现说明

## 已有结果与版本

历史实测提交为 cad9b1bee2a9e2633e4af1cad42a8b6a3d3a858b。
正常与恢复任务各180项产物核验通过，停机期间任务进入FAILED。
个人报告、截图和查询数据位于：
docs/students/241880585/microservice/

原始完整包及哈希见该目录的PACKAGE.md。
本次文档及导出参数改进不替换历史实测版本、任务或证据。

## 环境与输入

需要Linux、Python 3、Docker及Compose插件。
在仓库根目录执行。课程镜像须已存在本机；
Prometheus v3.5.0、Grafana 12.3.0须能下载或已离线导入。

本课程服务器的输入原件位于：
/root/241880556/devops-b09-microservice-v0.9-rc/data/e14-b4-b09

若当前检出缺少输入，可复制到data/e14-b4-b09，不覆盖已有目录：

```bash
mkdir -p data
if test ! -e data/e14-b4-b09; then
  cp -a /root/241880556/devops-b09-microservice-v0.9-rc/data/e14-b4-b09 data/
fi
```

其他机器需要另行取得同一输入目录；源码快照不等于完整实验输入。

输入仓库子目录：fixtures/e11e12-b1-real
Base：30ffe4c41492334478a2446a8be0662d3f31d478
Target：a7e3b644ca9b1b9d0b26bd41e839fcbf5ea1c293
候选Dockerfile SHA256：
1fa4739abd325c84e0ed4b3bbdcbcaf39c7c500fc0d80ba4707216e5cbe21a64

```bash
git -C data/e14-b4-b09/repo cat-file -e '30ffe4c41492334478a2446a8be0662d3f31d478^{commit}'
git -C data/e14-b4-b09/repo cat-file -e 'a7e3b644ca9b1b9d0b26bd41e839fcbf5ea1c293^{commit}'
sha256sum data/e14-b4-b09/candidate.Dockerfile
cat data/e14-b4-b09/request.json
```

请求预期输出为hello E3，并执行make test。

## 部署与检查

以下端口必须空闲；不要与其他成员的Compose项目混用。

```bash
export E14_ROOT="$PWD"
export E14_IMAGE=course-e11e12:e14-rc-5338183-b4
export E14_BUILDCHECKER_PORT=18681
export E14_ECHECKER_PORT=18682
export E14_DRAFT_PORT=18683
export E14_MDFIXER_PORT=18684

docker compose -f labs/observability/compose.yaml -p b09-ms-b3-241880585 config --quiet
docker compose -f labs/observability/compose.yaml -p b09-ms-b3-241880585 up -d --wait

for port in 18681 18682 18683 18684; do
  curl --max-time 5 -fsS "http://127.0.0.1:$port/health"
  curl --max-time 5 -fsS "http://127.0.0.1:$port/metrics"
done

curl --max-time 5 -fsS http://127.0.0.1:19190/api/v1/targets
curl --max-time 5 -fsS http://127.0.0.1:13100/api/health
```

Prometheus四业务目标应为up；Grafana预配置八面板。
Windows访问可使用SSH转发：
ssh -L 13100:127.0.0.1:13100 -L 19190:127.0.0.1:19190 root@47.96.146.48

## 三阶段执行顺序

在独立环境且确认无人使用该项目后执行故障实验。
先创建新目录，保存实际源码提交；不要复用历史目录。

```bash
mkdir -p work
export B3_OBS=$(mktemp -d work/b3-observability-reproduce.XXXXXX)
git rev-parse HEAD > "$B3_OBS/source-commit.txt"
cp data/e14-b4-b09/request.json "$B3_OBS/request.json"
```

每个阶段使用下列模板，将PHASE依次设置为normal、fault、recovery。
命令返回后保存退出码，再检查该阶段result.json的终态。

```bash
PHASE=normal
date -u +'%Y-%m-%dT%H:%M:%SZ' > "$B3_OBS/$PHASE-start-utc.txt"
python3 labs/e13e14/orchestrate.py --request data/e14-b4-b09/request.json --out "$B3_OBS/$PHASE-01" > "$B3_OBS/$PHASE-console.log" 2>&1
PHASE_EXIT=$?
printf '%s\n' "$PHASE_EXIT" > "$B3_OBS/$PHASE-exit.txt"
date -u +'%Y-%m-%dT%H:%M:%SZ' > "$B3_OBS/$PHASE-end-utc.txt"
```

1. normal：四服务健康时执行模板，预期SUCCEEDED。
2. fault：执行下面的stop，保持停机至少20秒，再以PHASE=fault执行模板，预期FAILED。
3. recovery：执行start；确认EChecker健康后，以PHASE=recovery执行模板，预期SUCCEEDED。

```bash
docker compose -f labs/observability/compose.yaml -p b09-ms-b3-241880585 stop echecker
```

故障阶段完成后恢复：

```bash
docker compose -f labs/observability/compose.yaml -p b09-ms-b3-241880585 start echecker
curl --max-time 5 -fsS http://127.0.0.1:18682/health
```

若健康检查尚未成功，等待后重查，再运行恢复任务。
即使故障实验中途报错，也应执行start恢复服务。

## 核验与导出

```bash
python3 labs/e13e14/verify_e14.py "$B3_OBS/normal-01"
python3 labs/e13e14/verify_e14.py "$B3_OBS/recovery-01"

docker compose -f labs/observability/compose.yaml -p b09-ms-b3-241880585 logs --no-color --timestamps --since "$(cat "$B3_OBS/normal-start-utc.txt")" buildchecker echecker draft mdfixer > "$B3_OBS/three-phase-services.log"

python3 labs/observability/export_evidence.py --root "$B3_OBS" --prometheus-url http://127.0.0.1:19190
```

导出前等待至少两个抓取周期。
预期导出验证三阶段终态、独立job/trace、关联日志、故障up=0及恢复后四目标up。
已有observability-export目录时拒绝覆盖，应保留原始结果。

按导出的Grafana固定时间链接保存截图，保留UTC范围。
指标计数单位是服务调用，端到端任务数与终态以result.json为准。
