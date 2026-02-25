# GitHub 议题关闭数据统计脚本

该脚本用于统计指定 GitHub 仓库在特定年份内，由特定用户关闭的议题（Issues）数量，并区分“已完成”（Completed）与“未计划”（Not Planned）两种关闭原因。

## 脚本目的
在维护大型开源项目时，了解维护者处理议题的活跃度及处理倾向（是修复了问题还是关闭了无效建议）对于项目管理和贡献评估非常重要。本脚本通过 GitHub GraphQL API 高效地获取并汇总这些数据。

## 使用方法

### 1. 前置要求
- 安装 [GitHub CLI (gh)](https://cli.github.com/) 并完成登录 (`gh auth login`)。
- 安装 [jq](https://stedolan.github.io/jq/) 用于处理 JSON 数据。

### 2. 执行脚本
脚本支持三个位置参数：年份、仓库名、用户名列表（可选）。

```bash
# 默认查询 2025 年 rmg-palette 仓库及预设用户
./analyze_gh_issues.sh

# 查询指定年份和仓库
./analyze_gh_issues.sh 2024 railmapgen/rmp-gallery

# 查询指定年份、仓库及自定义用户列表（逗号分隔）
./analyze_gh_issues.sh 2025 facebook/react user1,user2,user3
```

## 注意事项
- **API 限制**：脚本使用了 GitHub GraphQL API。对于极大型仓库或频繁调用，请注意 GitHub 的速率限制（Rate Limit）。
- **用户列表**：若未提供第三个参数，脚本将使用内置的默认维护者列表进行统计。
- **数据精度**：脚本利用 GitHub 的搜索索引定位关闭日期，结果准确性依赖于 GitHub 索引的更新情况。

## 完整脚本代码

```bash
#!/bin/bash

# --- 用户配置区 ---
YEAR="${1:-2025}"
REPO="${2:-railmapgen/rmg-palette}"
# -----------------

if [ -n "$3" ]; then
    IFS=',' read -r -a USERS <<< "$3"
else
    USERS=("linchen1965" "wongchito" "28yfang" "langonginc" "Swiftiecott" "thekingofcity")
fi

echo "正在分析 $REPO 在 $YEAR 年关闭的议题..."

# 1. 使用 GraphQL 的 search 直接获取数据并完成统计
gh api graphql --paginate -f query='
query($endCursor: String, $queryString: String!) {
  search(query: $queryString, type: ISSUE, first: 100, after: $endCursor) {
    nodes {
      ... on Issue {
        stateReason
        timelineItems(last: 1, itemTypes: [CLOSED_EVENT]) {
          nodes {
            ... on ClosedEvent {
              actor {
                ... on User { login }
                ... on Bot { login }
              }
            }
          }
        }
      }
    }
    pageInfo { hasNextPage endCursor }
  }
}' -f queryString="repo:$REPO is:issue is:closed closed:${YEAR}-01-01..${YEAR}-12-31" | \
jq -c '.data.search.nodes[]' | \
jq -s '
  [ .[] | {user: (.timelineItems.nodes[0].actor.login // "unknown"), reason: (.stateReason // "COMPLETED")} ] 
  | group_by(.user) | .[] | {user: .[0].user, completed: ([.[] | select(.reason=="COMPLETED")] | length), not_planned: ([.[] | select(.reason=="NOT_PLANNED")] | length)}
' > temp_results.jsonl

# 2. 打印表头
echo -e "\n| 用户名 | Completed | Not Planned | 总计 |"
echo -e "| :--- | :---: | :---: | :---: |"

# 3. 按照 USERS 列表打印
for user in "${USERS[@]}"; do
    RESULT=$(jq -r --arg u "$user" 'select(.user == $u) | @json' temp_results.jsonl || true)
    if [ -n "$RESULT" ]; then
        COMPLETED=$(echo "$RESULT" | jq -r '.completed')
        NOT_PLANNED=$(echo "$RESULT" | jq -r '.not_planned')
        TOTAL=$((COMPLETED + NOT_PLANNED))
        echo "| **$user** | $COMPLETED | $NOT_PLANNED | $TOTAL |"
    fi
done

rm temp_results.jsonl
```
