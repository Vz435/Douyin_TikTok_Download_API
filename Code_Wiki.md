# Douyin_TikTok_Download_API Code Wiki

## 目录
1. [项目概述](#项目概述)
2. [技术栈](#技术栈)
3. [项目架构](#项目架构)
4. [核心模块详解](#核心模块详解)
5. [关键类和函数](#关键类和函数)
6. [配置文件说明](#配置文件说明)
7. [依赖关系](#依赖关系)
8. [运行项目](#运行项目)

---

## 项目概述

**项目名称**: Douyin_TikTok_Download_API (抖音/TikTok API)

**版本**: V4.1.2

**项目简介**: 这是一个开箱即用的高性能异步数据爬取工具，支持抖音、TikTok和哔哩哔哩等平台，提供以下功能：
- 网页端批量解析（支持多平台混合解析）
- 在线下载无水印视频或图集
- RESTful API接口
- iOS快捷指令集成
- 丰富的数据接口（视频解析、用户数据、评论、直播等）

**许可证**: Apache License 2.0

---

## 技术栈

| 层级 | 技术/框架 | 用途 |
|------|----------|------|
| Web前端 | [PyWebIO](https://www.pyweb.io/) | 构建交互式Web界面 |
| API后端 | [FastAPI](https://fastapi.tiangolo.com/) | 构建高性能API服务 |
| 爬虫核心 | [HTTPX](https://www.python-httpx.org/) | 异步HTTP请求 |
| 配置管理 | PyYAML | 配置文件解析 |
| 服务器 | Uvicorn | ASGI服务器 |

---

## 项目架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        用户层                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Web 界面   │  │   API 调用   │  │ iOS 快捷指令 │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       应用层 (app/)                          │
│  ┌──────────────────┐         ┌──────────────────┐          │
│  │   Web 应用       │         │    API 服务       │          │
│  │  (PyWebIO)       │         │    (FastAPI)      │          │
│  └──────────────────┘         └──────────────────┘          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      爬虫层 (crawlers/)                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  抖音爬虫  │  │ TikTok爬虫 │  │ 哔哩哔哩  │  │  混合爬虫  │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 目录结构

```
/workspace/
├── app/                          # 应用层
│   ├── api/                      # API服务
│   │   ├── endpoints/            # API端点实现
│   │   │   ├── bilibili_web.py   # B站Web API
│   │   │   ├── douyin_web.py     # 抖音Web API
│   │   │   ├── download.py       # 下载API
│   │   │   ├── hybrid_parsing.py # 混合解析API
│   │   │   ├── ios_shortcut.py   # iOS快捷指令API
│   │   │   ├── tiktok_app.py     # TikTok App API
│   │   │   └── tiktok_web.py     # TikTok Web API
│   │   ├── models/               # 数据模型
│   │   │   └── APIResponseModel.py
│   │   └── router.py             # API路由
│   ├── web/                      # Web应用
│   │   ├── views/                # 视图组件
│   │   │   ├── About.py
│   │   │   ├── Document.py
│   │   │   ├── Downloader.py
│   │   │   ├── EasterEgg.py
│   │   │   ├── ParseVideo.py
│   │   │   ├── Shortcuts.py
│   │   │   └── ViewsUtils.py
│   │   └── app.py                # Web应用入口
│   └── main.py                   # 主应用入口
├── crawlers/                     # 爬虫层
│   ├── base_crawler.py           # 基础爬虫类
│   ├── bilibili/                 # B站爬虫
│   │   └── web/
│   ├── douyin/                   # 抖音爬虫
│   │   └── web/
│   ├── hybrid/                   # 混合爬虫
│   │   └── hybrid_crawler.py
│   ├── tiktok/                   # TikTok爬虫
│   │   ├── app/
│   │   └── web/
│   └── utils/                    # 工具类
│       ├── api_exceptions.py     # 异常定义
│       ├── logger.py             # 日志
│       └── utils.py
├── config.yaml                   # 主配置文件
├── requirements.txt              # 依赖列表
├── start.py                      # 开发启动脚本
└── Dockerfile                    # Docker配置
```

---

## 核心模块详解

### 1. 应用层 (app/)

#### 1.1 API服务 (app/api/)

**职责**: 提供RESTful API接口，处理HTTP请求并返回JSON数据。

**核心文件**:
- [router.py](file:///workspace/app/api/router.py): 统一路由管理，挂载所有端点
- [endpoints/](file:///workspace/app/api/endpoints/): 包含各个平台的具体API实现

**API分组**:
- **Hybrid-API**: 混合解析接口，自动识别平台
- **Douyin-Web-API**: 抖音网页版API
- **TikTok-Web-API**: TikTok网页版API
- **TikTok-App-API**: TikTok App API
- **Bilibili-Web-API**: B站网页版API
- **iOS-Shortcut**: iOS快捷指令接口
- **Download**: 下载接口

#### 1.2 Web应用 (app/web/)

**职责**: 提供交互式Web界面，使用PyWebIO构建。

**核心文件**:
- [app.py](file:///workspace/app/web/app.py): 主视图类 [MainView](file:///workspace/app/web/app.py#L32)
- [views/](file:///workspace/app/web/views/): 各功能页面组件

**主要功能**:
- 批量解析视频
- 在线下载
- API文档展示
- iOS快捷指令说明
- 关于页面

### 2. 爬虫层 (crawlers/)

#### 2.1 基础爬虫 (base_crawler.py)

**文件**: [base_crawler.py](file:///workspace/crawlers/base_crawler.py)

**类**: [BaseCrawler](file:///workspace/crawlers/base_crawler.py#L56)

**职责**: 提供异步HTTP请求的基础功能，包括：
- 连接池管理
- 请求重试机制
- 超时控制
- 错误处理
- 代理支持

#### 2.2 抖音爬虫 (crawlers/douyin/web/)

**文件**: [web_crawler.py](file:///workspace/crawlers/douyin/web/web_crawler.py)

**类**: [DouyinWebCrawler](file:///workspace/crawlers/douyin/web/web_crawler.py#L70)

**主要功能**:
- 视频数据解析 ([fetch_one_video](file:///workspace/crawlers/douyin/web/web_crawler.py#L89))
- 用户作品数据 ([fetch_user_post_videos](file:///workspace/crawlers/douyin/web/web_crawler.py#L113))
- 用户喜欢作品 ([fetch_user_like_videos](file:///workspace/crawlers/douyin/web/web_crawler.py#L133))
- 用户收藏作品 ([fetch_user_collection_videos](file:///workspace/crawlers/douyin/web/web_crawler.py#L152))
- 用户合辑作品 ([fetch_user_mix_videos](file:///workspace/crawlers/douyin/web/web_crawler.py#L165))
- 直播流数据 ([fetch_user_live_videos](file:///workspace/crawlers/douyin/web/web_crawler.py#L177))
- 评论数据 ([fetch_video_comments](file:///workspace/crawlers/douyin/web/web_crawler.py#L225))
- 工具方法：生成msToken、verify_fp、X-Bogus、A-Bogus等

**核心算法**:
- **A_Bogus**: 抖音API签名算法
- **X_Bogus**: 旧版签名算法（已废弃但保留）

#### 2.3 TikTok爬虫 (crawlers/tiktok/)

包含两个版本：
- **Web版**: [tiktok/web/web_crawler.py](file:///workspace/crawlers/tiktok/web/web_crawler.py)
- **App版**: [tiktok/app/app_crawler.py](file:///workspace/crawlers/tiktok/app/app_crawler.py)

**功能类似抖音爬虫**，支持：
- 视频解析
- 用户数据
- 评论数据
- 等等

#### 2.4 B站爬虫 (crawlers/bilibili/web/)

**文件**: [crawlers/bilibili/web/web_crawler.py](file:///workspace/crawlers/bilibili/web/web_crawler.py)

**主要功能**:
- 视频详情 ([fetch_one_video](file:///workspace/crawlers/bilibili/web/web_crawler.py))
- 视频播放地址 ([fetch_video_playurl](file:///workspace/crawlers/bilibili/web/web_crawler.py))
- 用户信息
- 评论数据
- 弹幕数据
- 直播数据

#### 2.5 混合爬虫 (crawlers/hybrid/)

**文件**: [hybrid_crawler.py](file:///workspace/crawlers/hybrid/hybrid_crawler.py)

**类**: [HybridCrawler](file:///workspace/crawlers/hybrid/hybrid_crawler.py#L44)

**核心方法**:
- [hybrid_parsing_single_video](file:///workspace/crawlers/hybrid/hybrid_crawler.py#L69): 自动识别URL平台并解析

**职责**: 统一入口，自动根据URL判断平台并调用对应爬虫。

---

## 关键类和函数

### 1. BaseCrawler 类

**位置**: [crawlers/base_crawler.py](file:///workspace/crawlers/base_crawler.py#L56)

**核心方法**:

| 方法 | 说明 |
|------|------|
| `fetch_response(endpoint)` | 获取原始HTTP响应 |
| `fetch_get_json(endpoint)` | 发送GET请求并解析JSON |
| `fetch_post_json(endpoint, params, data)` | 发送POST请求并解析JSON |
| `get_fetch_data(url)` | 底层GET请求实现，带重试 |
| `post_fetch_data(url, params, data)` | 底层POST请求实现 |
| `handle_http_status_error()` | HTTP错误处理 |

### 2. HybridCrawler 类

**位置**: [crawlers/hybrid/hybrid_crawler.py](file:///workspace/crawlers/hybrid/hybrid_crawler.py#L44)

**核心方法**:

| 方法 | 说明 |
|------|------|
| `hybrid_parsing_single_video(url, minimal)` | 混合解析单个视频，minimal参数控制返回数据量 |
| `get_bilibili_bv_id(url)` | 从B站URL提取BV号 |

### 3. DouyinWebCrawler 类

**位置**: [crawlers/douyin/web/web_crawler.py](file:///workspace/crawlers/douyin/web/web_crawler.py#L70)

**核心方法** (见上文"抖音爬虫"部分)

### 4. MainView 类

**位置**: [app/web/app.py](file:///workspace/app/web/app.py#L32)

**核心方法**:
- `main_view()`: Web应用主入口

### 5. 主应用入口

**位置**: [app/main.py](file:///workspace/app/main.py)

**功能**:
- 创建FastAPI应用
- 挂载API路由
- 挂载PyWebIO应用
- 启动Uvicorn服务器

---

## 配置文件说明

### 主配置文件: config.yaml

**位置**: [config.yaml](file:///workspace/config.yaml)

```yaml
# Web配置
Web:
  PyWebIO_Enable: true          # 是否启用Web界面
  Domain: https://douyin.wtf    # 域名
  PyWebIO_Theme: minty          # PyWebIO主题
  Max_Take_URLs: 30             # 最大批量URL数量
  Tab_Title: ...                 # 网页标题
  Easter_Egg: true               # 是否启用彩蛋
  Live2D_Enable: true            # 是否启用Live2D看板娘

# API配置
API:
  Host_IP: 0.0.0.0              # 监听IP
  Host_Port: 80                  # 监听端口
  Docs_URL: /docs                # API文档路径
  Redoc_URL: /redoc              # Redoc文档路径
  Version: V4.1.2                # API版本
  Download_Switch: true          # 是否启用下载功能
  Download_Path: "./download"    # 下载目录
```

### 各平台爬虫配置

每个平台爬虫都有自己的配置文件：
- [crawlers/douyin/web/config.yaml](file:///workspace/crawlers/douyin/web/config.yaml): 抖音配置
- [crawlers/tiktok/web/config.yaml](file:///workspace/crawlers/tiktok/web/config.yaml): TikTok Web配置
- [crawlers/tiktok/app/config.yaml](file:///workspace/crawlers/tiktok/app/config.yaml): TikTok App配置

**关键配置项**:
- `headers.Cookie`: 平台Cookie（重要，需自行获取）
- `headers.User-Agent`: 用户代理
- `proxies`: 代理配置

---

## 依赖关系

### requirements.txt 核心依赖

| 依赖包 | 版本 | 用途 |
|--------|------|------|
| fastapi | 0.110.2 | Web框架 |
| uvicorn | 0.29.0 | ASGI服务器 |
| httpx | 0.27.0 | 异步HTTP客户端 |
| pywebio | 1.8.3 | Web界面 |
| pydantic | 2.7.0 | 数据验证 |
| PyYAML | 6.0.1 | 配置文件解析 |
| rich | 13.7.1 | 终端输出美化 |
| tenacity | ~9.0.0 | 重试机制 |
| gmssl | 3.2.2 | 国密算法（用于签名） |
| pycryptodomex | 3.20.0 | 加密库 |

完整列表见: [requirements.txt](file:///workspace/requirements.txt)

---

## 运行项目

### 方式一: 开发环境直接运行

1. **安装依赖**
```bash
pip install -r requirements.txt
```

2. **配置Cookie**
   - 获取抖音/TikCookie
   - 编辑对应平台的 config.yaml

3. **启动服务**
```bash
# 开发模式（带热重载）
python start.py

# 或生产模式
python -m app.main
```

4. **访问**
   - Web界面: http://localhost
   - API文档: http://localhost/docs

### 方式二: Docker部署

```bash
# 拉取镜像
docker pull evil0ctal/douyin_tiktok_download_api:latest

# 运行容器
docker run -d --name douyin_tiktok_api -p 80:80 evil0ctal/douyin_tiktok_download_api
```

### 方式三: Linux一键部署脚本

```bash
wget -O install.sh https://raw.githubusercontent.com/Evil0ctal/Douyin_TikTok_Download_API/main/bash/install.sh && sudo bash install.sh
```

服务管理:
```bash
# 启动/停止
sudo systemctl start Douyin_TikTok_Download_API.service
sudo systemctl stop Douyin_TikTok_Download_API.service

# 开机自启
sudo systemctl enable Douyin_TikTok_Download_API.service
```

---

## API使用示例

### 混合解析视频

```
GET /api/hybrid/video_data?url={URL}&minimal=false
```

### 下载视频

```
GET /api/download?url={URL}&prefix=true&with_watermark=false
```

### 完整API文档

运行项目后访问: http://localhost/docs

---

## 重要注意事项

1. **Cookie配置**: 必须配置有效的抖音/TikTok Cookie，否则部分功能无法使用
2. **代理建议**: 建议将服务部署在能正常访问目标平台的地区
3. **风控规避**: 注意请求频率，避免触发平台风控
4. **合法使用**: 仅供学习交流使用，遵守相关法律法规

---

## 相关链接

- GitHub: https://github.com/Evil0ctal/Douyin_TikTok_Download_API
- 演示站点: https://douyin.wtf/
- API文档: https://douyin.wtf/docs
- 赞助: https://afdian.net/@evil0ctal
