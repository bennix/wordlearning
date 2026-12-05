# 🎓 智能词汇学习系统

> **License / 许可:** Original code authored by bennix: **GPL-3.0-only**.
> Upstream and third-party material retain their original terms and notices.
> See [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md) for the current licensing scope.


一个基于科学记忆理论的智能英语词汇学习应用，集成词汇量测试、个性化学习计划、智能复习管理和学习统计等功能。

## ✨ 主要功能

### 📊 词汇量测试
- **智能自适应测试**：根据答题情况动态调整题目难度
- **准确水平评估**：包含初中、高中、CET4、CET6、托福、SAT等6个级别
- **详细结果分析**：提供正确率、估计词汇量等详细统计
- **语音支持**：支持单词真人发音，提升学习体验

### 📚 个性化学习计划
- **科学分级学习**：根据测试结果制定针对性学习计划
- **每日学习任务**：智能推荐每日学习单词，循序渐进
- **掌握度测试**：通过测试验证学习效果，确保真正掌握
- **多重学习模式**：支持认识/不认识快速标记和选择题测试

### 🔄 智能复习管理
- **遗忘曲线算法**：基于艾宾浩斯遗忘曲线科学安排复习时间
- **智能复习提醒**：自动计算复习时间点（1天、3天、7天、15天、30天、60天）
- **难度分级复习**：根据掌握程度调整复习频率
- **复习效果追踪**：记录复习次数和效果，持续优化

### 📈 学习统计分析
- **全面学习统计**：追踪已学单词数、复习次数、学习天数等
- **学习进度可视化**：各级别学习进度图表展示
- **连续学习记录**：激励持续学习的成就系统
- **详细数据分析**：多维度学习数据分析和展示

## 📁 项目结构

```
wordlearning/
├── index.html              # 主应用界面
├── server.py              # Python本地服务器
├── 1-初中-顺序.json       # 初中级别词汇数据
├── 2-高中-顺序.json       # 高中级别词汇数据
├── 3-CET4-顺序.json       # CET4级别词汇数据
├── 4-CET6-顺序.json       # CET6级别词汇数据
├── 6-托福-顺序.json       # 托福级别词汇数据
├── 7-SAT-顺序.json        # SAT级别词汇数据
└── README.md              # 项目说明文档
```

## 🚀 快速开始

### 方法一：使用Python本地服务器（推荐）

1. **克隆项目**
   ```bash
   git clone https://github.com/bennix/wordlearning.git
   cd wordlearning
   ```

2. **启动服务器**
   ```bash
   python server.py
   ```
   或
   ```bash
   python3 server.py
   ```

3. **访问应用**
   - 服务器会自动打开浏览器
   - 或手动访问：http://localhost:8000

### 方法二：直接打开HTML文件

1. 下载所有文件到本地目录
2. 使用现代浏览器直接打开 `index.html`
3. 确保所有JSON词汇文件在同一目录下

## 🎯 使用指南

### 1. 词汇量测试
- 点击"词汇量测试"标签开始评估
- 系统将随机出题，根据正确率评估水平
- 测试完成后可生成个性化学习计划

### 2. 开始学习
- 在"学习计划"中查看推荐的学习内容
- 选择对应级别开始学习
- 对每个单词标记"认识"或"不认识"
- 完成学习后可进行掌握度测试

### 3. 复习管理
- 系统自动安排需要复习的单词
- 在"复习管理"中查看复习计划
- 按时复习以巩固学习效果

### 4. 学习统计
- 在"学习统计"中查看详细的学习数据
- 了解各级别的学习进度
- 追踪学习天数和连续学习记录

## 🔧 技术特点

- **纯前端实现**：使用HTML5、CSS3、JavaScript开发
- **响应式设计**：支持桌面和移动设备
- **本地数据存储**：使用localStorage保存学习进度
- **语音合成API**：支持英语单词发音
- **科学算法**：遗忘曲线、自适应测试等算法支持

## 📊 词汇数据

项目包含超过30,000个英语单词，覆盖：
- **初中词汇**：约1,500词
- **高中词汇**：约3,500词  
- **CET4词汇**：约4,500词
- **CET6词汇**：约6,000词
- **托福词汇**：约8,000词
- **SAT词汇**：约12,000词

## 🌟 核心特色

1. **科学记忆算法**：基于艾宾浩斯遗忘曲线的智能复习
2. **自适应学习**：根据个人水平定制学习内容
3. **多维度测试**：识别测试和选择题测试相结合
4. **语音助学**：真人发音辅助记忆
5. **数据可视化**：清晰直观的学习进度展示
6. **离线使用**：支持本地部署，无需网络连接

## 🛠️ 系统要求

- **浏览器**：Chrome 60+、Firefox 55+、Safari 12+、Edge 79+
- **Python**：3.6+（使用本地服务器时）
- **存储空间**：约25MB（包含所有词汇数据）

## 📄 许可证

本项目中 bennix 原创代码采用 GPL-3.0-only - 查看 [LICENSE](LICENSE) 文件了解详情

## 🤝 贡献

欢迎提交问题和功能请求！

1. Fork 项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📞 支持

如果您遇到任何问题或有任何建议，请：
- 提交 [Issue](https://github.com/bennix/wordlearning/issues)
- 发送邮件到项目维护者

## 🎉 致谢

感谢所有为这个项目做出贡献的开发者和用户！

---

⭐ 如果这个项目对您有帮助，请给我们一个Star！

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
