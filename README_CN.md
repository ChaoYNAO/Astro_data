# 天文数据下载工具集 (Astronomical Data Download Toolkit)

[English](README.md) | [简体中文](README_CN.md)

本仓库整合了多个主流空间任务与地面巡天的天文数据下载工具，方便批量获取和管理观测数据。

## 支持的天文数据档案

本仓库目前整合了以下主流天文巡天与数据库的数据下载工具：

| 巡天 / 任务 | 数据类型 | 简介 |
| :--- | :--- | :--- |
| **TESS** | 光变曲线、TPF、FFI | 凌日系外行星巡天卫星的高频空间测光数据（通过 MAST 获取）。 |
| **Kepler / K2** | 光变曲线、TPF | 开普勒空间望远镜的长基线高精度空间测光数据（通过 MAST 获取）。 |
| **LAMOST** | 光谱、星表 | 郭守敬望远镜的低分辨率与中分辨率光学光谱及恒星参数星表。 |
| **Gaia** | 天体测量、测光、光谱 | 欧空局 Gaia 任务的高精度天体测量、测光、视向速度及历元数据。 |
| **ZTF** | 光变曲线、图像 | 兹威基瞬变设施（Zwicky Transient Facility）的广域光学时域测光数据。 |
| **ASAS-SN** | 光变曲线 | 全天自动超新星巡天（All-Sky Automated Survey for Supernovae）的全天光学时域光变曲线。 |
| **APOGEE** | 高分光谱、视向速度 | SDSS/APOGEE 巡天的高分辨率近红外光谱、视向速度及恒星元素丰度数据。 |

## 目录结构

```text
.
├── tools/                  # 各数据源对应的独立下载脚本 / 模块
│   ├── tess_download.py
│   ├── kepler_download.py
│   ├── lamost_download.py
│   ├── gaia_download.py
│   ├── ztf_download.py
│   ├── asassn_download.py
│   └── apogee_download.py
├── configs/                # 目标源列表与查询参数配置模板 (YAML/CSV)
├── examples/               # 使用示例脚本与 Jupyter Notebook
├── data/                   # 默认数据输出目录（已加入 .gitignore）
├── requirements.txt        # Python 依赖包列表
├── README.md               # 英文说明文档
├── README_CN.md            # 中文说明文档
└── LICENSE                 # MIT 开源许可证
