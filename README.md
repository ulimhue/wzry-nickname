# 王者荣耀重复名生成器

在昵称中插入不可见 Unicode 字符，生成重复名。

## 使用

### 在线

> https://ulimhue.github.io/wzry-nickname/

### 本地运行

用浏览器打开 `index.html` 即可使用。

或者启动本地服务：

```powershell
npx serve .                    # 按终端输出的地址访问

python -m http.server 8000     # 访问 http://localhost:8000
```

### 步骤

1. 输入昵称
2. 生成昵称
3. 复制昵称

## 项目结构

```
index.html            页面结构
styles.css            样式
app.js                逻辑
tools/audit.mjs       开发期审计：类名覆盖、id、零外链、CSP 等约 50 项检查
.github/workflows/    GitHub Pages 部署
```

## 开发

```powershell
node tools/audit.mjs   # 改动类名、样式或结构后运行，防止静默塌陷
```
