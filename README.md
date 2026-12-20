# 智枢 AI (ZhiShu AI) · 企业级私有知识库与智能办公中台

[![Java 17](https://img.shields.io/badge/Java-17-orange.svg)](https://openjdk.org/)
[![Spring Boot 3.5](https://img.shields.io/badge/Spring%20Boot-3.5.8-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![LangChain4j](https://img.shields.io/badge/LangChain4j-1.17-blue.svg)](https://docs.langchain4j.dev/)
[![Vue 3](https://img.shields.io/badge/Vue-3.5-42b883.svg)](https://vuejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://www.docker.com/)

> 🌐 **在线生产演示**：[https://bi.jwkang.me](https://bi.jwkang.me)（体验账号：`test` / `666666`）  
> 🏠 **个人作品集主页**：[https://jwkang.me](https://jwkang.me)

## 项目简介

**智枢 AI（ZhiShu AI）** 是面向企业私有化 AI 落地与智能办公场景定制开发的全栈业务中台（基于开源项目二次开发与生产化加固），包含 **C 端企业智能办公门户** 与 **B 端运营管理后台**，完整覆盖多模型统一纳管、私有知识库向量检索、企业快捷办公场景、Sa-Token RBAC 权限管控与云原生生产部署。

## 系统架构

```text
Browser (HTTPS / HTTP3)
   │
   ▼
[ Caddy 自动 HTTPS 反向代理 ]
   └── bi.jwkang.me ──► [ Vue 3 企业办公门户 (Nginx) ]
                              │ /prod-api/*
                              ▼
                    [ Spring Boot 3.5 + LangChain4j 后端 ]
                      ├── MySQL 8.0      (业务数据 / RBAC 权限 / 模型配置 / 审计)
                      ├── Redis 6.2      (Redisson 分布式锁 / 会话缓存 / 限流)
                      ├── Weaviate 1.30  (企业私有知识库高维向量检索)
                      └── MinIO          (PDF / Word / PPT 多格式文档对象存储)
```

## 核心特性与二次开发亮点

1. **企业级双端全栈与 RBAC 权限管控**：基于 Spring Boot 3.5 + MyBatis-Plus + Sa-Token + JWT 构建高可用 Java 后端，配套 Vue 3 + TypeScript 定制化前端，实现多租户数据隔离、模型密钥纳管、用户 Token 配额计费与操作日志审计。
2. **品牌重构与企业办公场景定制**：重构 Vue 3 前端品牌体系（自定义 SVG Logo、登录页改造、去除开源标识），并在对话首页新增 **企业制度报销问答 / 研发周报大纲 / 商业合同风控初审 / Java+MySQL 慢查询诊断** 一键快捷办公卡片。
3. **多模型统一接入与 SSE 流式对话**：基于 LangChain4j 封装多模型适配层，实测打通阿里云百炼（`qwen-plus`、`qwen-max`、`text-embedding-v3`）并兼容 OpenAI / DeepSeek 协议动态切换，结合 SSE 流式输出降低首字延迟。
4. **私有知识库 RAG 与向量检索**：结合 MinIO 对象存储与文档解析分块流水线，基于 Weaviate 构建企业私有知识库语义索引，支撑内部规章与业务文档精准问答。
5. **生产级容器编排与资源安全加固**：通过 `deploy/docker-compose.prod.yaml` 编排七大微服务，实施内网 `127.0.0.1` 端口隔离、JVM 堆内存限制（`-Xmx1280m`）、MySQL InnoDB 缓冲池调优及 Caddy 自动 HTTPS 证书管理。

## 快速部署

```bash
# 1. 构建定制 Vue 3 前端镜像
cd frontend
docker build -f Dockerfile.frontend -t zhishu-ai-web:custom .

# 2. 启动全栈微服务（MySQL 8 / Redis / Weaviate / MinIO / Java 后端 / 双前端）
cd ../deploy
docker compose -f docker-compose.prod.yaml up -d
```

## 致谢与许可

本项目后端与前端基础能力基于开源项目 `ageerle/ruoyi-ai` 与 `ageerle/ruoyi-web` 进行企业级二次开发、品牌重构与云端生产加固，遵循原项目开源协议。
