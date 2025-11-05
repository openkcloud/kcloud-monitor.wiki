# Welcome to KCloud Monitor

![GitHub license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)
![Python version](https://img.shields.io/badge/python-3.12-green.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.119%2B-teal.svg)
![API Version](https://img.shields.io/badge/API-v0.1.0-blue)

[![Korean](https://img.shields.io/badge/lang-한국어-red)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue)](README_EN.md)

**KCloud Monitor**는 AI 반도체(GPU, NPU)와 클라우드 인프라의 전력 소비 및 성능을 통합 모니터링하는 FastAPI 기반 REST API 플랫폼입니다.

## 주요 기능

- 🚀 **AI 반도체 모니터링**: GPU(NVIDIA DCGM), NPU(Furiosa/Rebellions) 실시간 모니터링
- 📊 **통합 전력 분석**: 클러스터/노드/네임스페이스별 전력 분해 분석 및 PUE 계산
- 🌐 **멀티 클러스터**: 여러 Kubernetes 클러스터 통합 관리
- ⚡ **실시간 스트리밍**: WebSocket/SSE를 통한 실시간 데이터 푸시
- 📁 **다양한 내보내기**: JSON, CSV, Excel, Parquet, PDF 지원
- 🔧 **7-도메인 아키텍처**: Accelerators, Infrastructure, Hardware, Clusters, Monitoring, Export, System

## 빠른 시작

```bash
# Docker로 실행
git clone https://github.com/openkcloud/kcloud-monitor.git
cd kcloud-monitor
cp .env.example .env  # Prometheus URL 설정
docker-compose up -d

# API 문서 확인
open http://localhost:8000/docs
```

## 문서

| 문서 | 설명 |
|------|------|
| [README](https://github.com/openkcloud/kcloud-monitor/blob/main/README.md) | 프로젝트 개요 및 설치 가이드 (한국어) |
| [README_EN](https://github.com/openkcloud/kcloud-monitor/blob/main/README_EN.md) | Project overview and installation guide (English) |
| [Quick Start](https://github.com/openkcloud/kcloud-monitor/blob/main/docs/QUICK_START.md) | 빠른 시작 가이드 |
| [API Guide](https://github.com/openkcloud/kcloud-monitor/blob/main/docs/API_GUIDE.md) | API 엔드포인트 상세 명세 |
| [Architecture](https://github.com/openkcloud/kcloud-monitor/blob/main/docs/ARCHITECTURE_OVERVIEW.md) | 시스템 아키텍처 개요 |
| [API Swagger](http://localhost:8000/docs) | 인터랙티브 API 문서 (실행 후) |

## 기술 스택

- **Framework**: FastAPI 0.119+, Python 3.12
- **Data Sources**: Prometheus, DCGM, Kepler, IPMI
- **AI 가속기**: NVIDIA GPU, Furiosa NPU, Rebellions NPU
- **Export**: CSV, Excel, Parquet, PDF

## 커뮤니티

- **GitHub Repository**: [openkcloud/kcloud-monitor](https://github.com/openkcloud/kcloud-monitor)
- **Issues**: [버그 리포트 및 기능 제안](https://github.com/openkcloud/kcloud-monitor/issues)
- **Discussions**: [커뮤니티 토론](https://github.com/openkcloud/kcloud-monitor/discussions)

## 라이선스

Apache License 2.0 - [LICENSE](https://github.com/openkcloud/kcloud-monitor/blob/main/LICENSE)

---

**KCloud Monitor** | AI 반도체 통합 모니터링 플랫폼

Copyright 2025 OpenKCloud Community