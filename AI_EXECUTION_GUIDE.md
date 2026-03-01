# AI执行文明扫描Skill指南

基于2026年2月28日Gemini执行"文明全息扫描仪 3.7" skill的经验总结。

## 🎯 执行概览

### 成功案例
- **城市**: 广州
- **日期**: 2026-03-01 至 2026-03-03
- **执行AI**: Gemini CLI 0.31.0
- **执行时间**: 约4分钟
- **输出质量**: 高质量，完整遵循协议

### 技术成就
1. ✅ 处理2300+字复杂skill描述
2. ✅ 生成11个模块的完整表格化输出
3. ✅ 严格遵循所有逻辑约束
4. ✅ 智能处理周日自适应和闭馆检查

## 🔧 执行流程优化

### 1. 输入准备
```bash
# 创建完整查询文件
cat > query.txt << 'EOF'
请执行"文明全息扫描仪 3.7" skill，严格按照skill的所有协议和约束执行。

## Skill内容：
[完整skill文档内容]

## 执行参数：
- 地点：广州
- 起止时间：20260301-20260303
- 日期范围：2026-03-01 至 2026-03-03
- 停留天数：3天

## 执行要求：
1. 严格按照skill协议执行，从Prefix开始
2. 按顺序执行所有11个Skill模块
3. 所有输出使用表格格式
4. 确保数据密度（每个Skill 01-06 ≥10项）
5. 最终输出完整的doc友好格式报告
6. 以Suffix结束
EOF
```

### 2. 执行命令
```bash
# 使用5分钟超时
timeout 300 gemini -p "$(cat query.txt)" 2>&1 | tee output.txt
```

### 3. 监控策略
- **超时设置**: 300秒（5分钟）
- **进度监控**: 定期检查进程状态
- **错误处理**: 捕获API错误和超时

## 📊 性能分析

### 响应时间分布
- **简单查询**: < 30秒
- **中等复杂度**: 1-2分钟
- **高复杂度**: 2-4分钟
- **工具调用**: 可能更长（依赖外部服务）

### 资源消耗
- **内存**: 中等（处理长上下文）
- **CPU**: 中等（复杂思考过程）
- **网络**: 低（除非调用外部API）

### 稳定性
- **成功率**: 高（在合适超时下）
- **一致性**: 高（相同输入产生相似输出）
- **可靠性**: 高（完成复杂任务）

## 🚀 优化建议

### 1. 超时策略优化
```bash
# 分级超时策略
if [ "$QUERY_COMPLEXITY" = "simple" ]; then
  TIMEOUT=60
elif [ "$QUERY_COMPLEXITY" = "medium" ]; then
  TIMEOUT=180
else
  TIMEOUT=300
fi
```

### 2. 缓存机制
```bash
# 基于城市和日期的缓存
CACHE_KEY="${CITY}_${START_DATE}_${END_DATE}"
if [ -f "cache/$CACHE_KEY.txt" ]; then
  cat "cache/$CACHE_KEY.txt"
else
  # 执行并缓存
  gemini -p "$QUERY" | tee "cache/$CACHE_KEY.txt"
fi
```

### 3. 错误恢复
```bash
# 重试机制
MAX_RETRIES=3
RETRY_COUNT=0

while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
  timeout 300 gemini -p "$QUERY" && break
  RETRY_COUNT=$((RETRY_COUNT+1))
  sleep 10
done
```

## 🔍 问题诊断

### 常见问题
1. **超时**: 增加超时时间或简化查询
2. **格式错误**: 检查表格格式要求
3. **数据不足**: 放宽数据密度要求或提供更多上下文
4. **API错误**: 检查API配置和网络连接

### 调试技巧
```bash
# 启用调试模式
GEMINI_DEBUG=1 gemini -p "test" 2>&1 | head -50

# 检查进程状态
ps aux | grep gemini

# 查看日志文件
tail -f /tmp/gemini_output.log
```

## 📈 扩展应用

### 1. 多城市批量处理
```bash
CITIES=("广州" "北京" "上海" "西安")
for CITY in "${CITIES[@]}"; do
  echo "处理城市: $CITY"
  # 生成查询并执行
done
```

### 2. 时间范围分析
```bash
# 分析不同季节的行程
SEASONS=("春季" "夏季" "秋季" "冬季")
for SEASON in "${SEASONS[@]}"; do
  echo "分析$SEASON行程"
  # 调整日期和天气考虑
done
```

### 3. 个性化定制
```bash
# 根据用户偏好调整
if [ "$USER_PREFERENCE" = "历史" ]; then
  # 侧重Skill 01-04
elif [ "$USER_PREFERENCE" = "美食" ]; then
  # 侧重Skill 05
elif [ "$USER_PREFERENCE" = "艺术" ]; then
  # 侧重Skill 03
fi
```

## 🎨 输出优化

### 1. 格式美化
```markdown
# 使用emoji和分隔线增强可读性
## 🧠 Skill 01：名人锚点
---
| 列1 | 列2 | 列3 |
|-----|-----|-----|
```

### 2. 内容增强
- **添加图片引用**: `![描述](图片URL)`
- **添加地图链接**: `[查看地图](地图URL)`
- **添加参考链接**: `[了解更多](参考URL)`

### 3. 交互元素
- **可折叠章节**: 使用HTML细节标签
- **可排序表格**: 添加排序提示
- **可过滤内容**: 添加筛选建议

## 🔗 集成方案

### 1. 与天气API集成
```bash
# 获取实时天气
WEATHER=$(curl -s "wttr.in/广州?format=%c+%t")
# 传递给AI
gemini -p "基于天气$WEATHER规划行程"
```

### 2. 与票务API集成
```bash
# 获取门票信息
TICKETS=$(get_tickets "广州" "2026-03-01")
# 整合到查询中
```

### 3. 与翻译服务集成
```bash
# 多语言支持
if [ "$LANGUAGE" != "zh" ]; then
  QUERY=$(translate "$QUERY" "$LANGUAGE")
fi
```

## 📋 质量保证

### 1. 验证清单
- [ ] 所有11个Skill模块都有输出
- [ ] 每个Skill 01-06有≥10项数据
- [ ] 表格格式正确
- [ ] 日期格式为YYYY-MM-DD
- [ ] 包含游览和交通耗时
- [ ] 周日自适应逻辑正确
- [ ] 闭馆检查正确
- [ ] 输出为doc友好格式

### 2. 自动化测试
```bash
# 运行测试套件
./test_civilization_skill.sh
```

### 3. 性能监控
```bash
# 监控执行时间和资源使用
monitor_execution "gemini -p '$QUERY'"
```

## 🚀 未来改进

### 1. 实时数据集成
- 实时天气更新
- 实时票务信息
- 实时交通状况

### 2. 个性化推荐
- 基于用户历史的推荐
- 基于偏好的优化
- 基于预算的调整

### 3. 多模态输出
- 生成地图可视化
- 生成时间轴图表
- 生成预算表格

## 📚 参考资料

1. **Gemini CLI文档**: https://ai.google.dev/gemini-api/docs
2. **文明扫描skill协议**: SKILL.md
3. **执行日志**: gemini_civilization_output.txt
4. **飞书文档**: https://feishu.cn/docx/Ae97dDirIogLBxxVmtjcUFXhnpd

---

**最后更新**: 2026年2月28日  
**基于版本**: 文明全息扫描仪 3.7  
**测试AI**: Gemini CLI 0.31.0  
**状态**: 已验证 ✅