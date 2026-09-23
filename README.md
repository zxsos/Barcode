# 🏷️ 条形码生成器

一个功能丰富、界面美观的条形码生成工具，支持生成、下载和打印条形码。

![版本](https://img.shields.io/badge/版本-1.0.0-blue.svg)
![许可证](https://img.shields.io/badge/许可证-MIT-green.svg)
![平台](https://img.shields.io/badge/平台-Web-orange.svg)

## 🚀 快速开始

### 📦 项目结构
```
qcode/
├── index.html          # 主页面文件
├── script.js           # 核心功能脚本
├── styles.css          # 样式表
├── README.md           # 项目说明文档
└── lib/               # 依赖库
    ├── JsBarcode.all.min.js  # 条形码生成库
    └── tailwind.min.css      # Tailwind CSS 框架
```

### 🔧 安装和运行
1. **克隆或下载项目**
   ```bash
   git clone [项目地址]
   cd qcode
   ```

2. **本地运行**
   - 方式一：直接在浏览器中打开 `index.html`
   - 方式二：使用本地服务器（推荐）
     ```bash
     # 使用 Python
     python -m http.server 8000
     
     # 使用 Node.js
     npx http-server
     
     # 使用 Live Server 扩展（VS Code）
     ```

3. **访问应用**
   - 直接打开：`file:///path/to/qcode/index.html`
   - 本地服务器：`http://localhost:8000`

## 📖 使用指南

### 基本使用
1. **输入数字**：在输入框中输入任意长度的数字
2. **生成条形码**：点击"生成条形码"按钮
3. **下载图片**：点击"下载条形码"保存为 PNG 格式
4. **打印条形码**：点击"打印条形码"设置打印参数

### 高级功能
- **颜色设置**：展开颜色设置面板，自定义条形码颜色
- **历史管理**：查看历史记录，快速重新生成
- **黑夜模式**：点击右上角按钮切换主题
- **批量打印**：在打印设置中调整数量和布局

### 键盘快捷键
- `Enter`：生成条形码
- `Esc`：关闭打印设置对话框
- `Ctrl + ↑/↓`：调整打印数量（在打印对话框中）



## 🔧 自定义配置

### 修改默认设置
编辑 `script.js` 中的配置变量：
```javascript
// 修改历史记录数量限制
const MAX_HISTORY_ITEMS = 20;

// 修改默认打印设置
const DEFAULT_PRINT_WIDTH = 3;
const DEFAULT_PRINT_HEIGHT = 120;
const DEFAULT_PRINT_QUANTITY = 1;
```

### 添加新的颜色预设
在 `index.html` 中添加新的预设按钮：
```html
<button type="button" onclick="applyColorPreset('#FF6B6B', '#F8F9FA')"
        class="click-effect w-8 h-8 rounded border-2 border-gray-300">
    <!-- 预设样式 -->
</button>
```

### 自定义打印样式
修改 `styles.css` 中的打印媒体查询：
```css
@media print {
    /* 自定义打印样式 */
    .custom-print-layout {
        /* 您的样式 */
    }
}
```

### 本地服务器
```bash
# Nginx 配置示例
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/qcode;
    index index.html;
}

# Apache 配置示例
<VirtualHost *:80>
    DocumentRoot /path/to/qcode
    ServerName your-domain.com
</VirtualHost>
```

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。
---

⭐ 如果这个项目对您有帮助，请考虑给它一个星标！
