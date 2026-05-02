# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 이 Vault에 대하여

해양융합디자인 박사과정(뽁샘)의 연구·특허·R&D 작업을 위한 Obsidian 노트 Vault입니다. 주요 연구 주제는 스쿠버다이빙 기반 장애인(자폐 스펙트럼 등) 재활 프로그램, 수중 항법 특허, 해양 교육 사이트 기획입니다.

## 폴더 구조

| 폴더 | 용도 |
|------|------|
| `연구논문/` | 스킨스쿠버·장애인 재활 관련 논문 및 PDF |
| `특허/` | 수중 항법 시스템 등 특허 아이디어 메모 |
| `R&D/` | R&D 사업계획 초안 |
| `참고/` | 논문 작성 참고용 PDF 자료 |
| `법률/` | 법률 문서 (주택조합 관련) |
| `장애인/`, `장애인협회/` | 장애인 관련 자료 |
| `아이디어/` | 기획 아이디어 메모 |
| `고민/` | 의사결정 메모 |
| `프롬프트/` | AI 프롬프트 초안 |
| `BMO/` | BMO Chatbot 설정 및 프로필 |

## 설치된 플러그인

- **BMO Chatbot** — Vault 내 AI 채팅. `BMO/Profiles/BMO.md`가 모델·파라미터 설정 파일, `BMO/Boksam.md`가 "유정이" 페르소나 프롬프트.
- **Smart Connections** — 노트 간 의미 기반 연결 탐색 (`.smart-env/` 폴더에 인덱스 저장).
- **Dataview** — 노트 메타데이터 기반 쿼리 및 테이블 생성.
- **Obsidian Citation Plugin + Zotero Desktop Connector** — Zotero 라이브러리 연동 학술 인용 삽입.
- **Terminal** — Vault 내 터미널 실행.

## BMO Chatbot 페르소나 ("유정이")

`BMO/Boksam.md`에 정의된 AI 어시스턴트:
- 해양융합디자인 박사이자 특허 전략가 역할
- 연구·특허·R&D 사업계획 초안 작성 및 정리 보조
- **DBR (Design-Based Research)** 방법론 중심으로 논문 작성 지원
- 학술적·전문적 용어 + 친절하고 유머러스한 톤

## 노트 작성 규칙

- Obsidian 내부 링크: `[[파일명]]`
- PDF·이미지 임베드: `![[파일명.pdf]]`
- 노트 상단 YAML 프론트매터로 메타데이터 기록
- 학술 인용은 Zotero Citation Plugin 사용
