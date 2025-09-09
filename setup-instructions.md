# Claude Code Assistant 安装指南

## 步骤1: 推送文件到GitHub

由于需要认证，请您手动执行以下命令：

```bash
# 添加所有文件
git add -A

# 提交更改
git commit -m "Add Claude Code Assistant workflow and documentation"

# 推送到GitHub（可能需要输入用户名和密码）
git push git-demo master
```

如果推送失败，您可能需要：
1. 设置GitHub用户名和邮箱
2. 创建Personal Access Token用于认证

## 步骤2: 在GitHub中设置API密钥

1. 访问您的仓库设置页面：
   https://github.com/we-enjoy-today/git-demo/settings/secrets/actions

2. 点击 "New repository secret"

3. 添加密钥：
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: [您的Claude API密钥]

## 步骤3: 获取Claude API密钥

1. 访问：https://console.anthropic.com
2. 登录您的账户
3. 创建一个新的API密钥
4. 复制密钥值

## 步骤4: 测试安装

推送文件并设置密钥后：

1. 在仓库中创建一个新Issue
2. 在Issue中评论：`@claude 你好！请帮我检查这个仓库的设置`
3. Claude应该会自动回复

## 文件说明

- `.github/workflows/claude.yml` - GitHub Actions工作流
- `README.md` - 仓库说明文档
- `setup-instructions.md` - 本安装指南