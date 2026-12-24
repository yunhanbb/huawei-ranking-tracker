# Huawei Ranking Tracker

这个项目通过 GitHub Actions 自动抓取数据，并通过 GitHub Pages 发布静态看板。

## GitHub Pages

- 看板首页：<https://yunhanbb.github.io/huawei-ranking-tracker/>

## 页面内容

首页展示华为云开发者大赛指定队伍的公开榜单信息：

- 当前排名、排位变动、百分比位置、分数、参赛阶段、截榜时间与榜单刷新时间
- 与第 1 名、Top 20 门槛的分差概览
- 基于自动抓取快照（`site/data/history.json`）的榜单分数 / 排名趋势图，并融合当前期高分提交演进曲线（`site/data/submission_history.json`，仅收录高于 `140,000,000` 的成绩）
- 目标队伍附近的邻近榜单对比（前后各 5 名及超越差值）与高分提交记录切换
- Top 20 排名分数柱状图

当前默认监控目标：

- 比赛：华为算法挑战赛第40期-大规模推理请求内核图在线调度难题
- 比赛页面：<https://developer.huaweicloud.com/competition/information/1300000410/ranking>
- 队伍：`hid_rl3ei4awlp8cx6k`

## 自动更新

`.github/workflows/update-and-deploy.yml` 会每 20 分钟运行一次，也可以在 GitHub Actions 页面手动触发。

每次运行会：

1. 抓取华为云比赛排名数据，更新 `site/data/rankings.json` 和 `site/data/history.json`。
2. 将更新后的数据提交回仓库。
3. 使用 GitHub Pages 部署 `site/` 目录。

## 修改监控目标

监控的比赛和队伍配置在 `config.json`：

```json
{
  "targets": [
    {
      "name": "Huawei Algorithm Challenge 40",
      "competition_url": "https://developer.huaweicloud.com/competition/information/1300000410/ranking",
      "competition_url_id": "1300000410",
      "team": "hid_rl3ei4awlp8cx6k"
    }
  ],
  "page_size": 100,
  "history_limit": 1000
}
```

`team` 可以填写队伍名、队伍 ID 或成员用户名（如 `hyosungsink`）。如果要固定某个赛段，可以在目标里补充 `stage_id`。
