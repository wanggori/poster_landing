---
description: Antigravity(AI 에이전트)를 활용한 고성능 랜딩페이지 제작 워크플로우
---

# Antigravity 랜딩페이지 제작 워크플로우 (v2)

이 워크플로우는 AI 에이전트(Antigravity)와 직접 소통하며 `prompts/`와 `knowledge/`에 저장된 자산을 활용해 고성능 페이지를 제작하는 시스템입니다.

## 1. 준비 단계 (Knowledge Base)
- **전략/디자인 참고**: 방대한 자료나 가이드라인은 `knowledge/` 폴더에 마크다운 파일로 저장하세요.
- **실행 방법**: Antigravity에게 `"knowledge/design-rules.md 파일을 읽고 이 원칙에 따라 진행해줘"`라고 명령하세요.

## 2. 작업 단계 (Prompts)
- **마스터 프롬프트 활용**: 각 단계별 핵심 지시사항은 `prompts/` 폴더에서 관리합니다.
    - [1-analysis.md](file:///c:/Users/%EA%B9%80%EC%95%88%EA%B3%BC%20%EC%82%AC%EB%AC%B4%EC%8B%A4%20-1/Desktop/omadbasecamp/landingpage-maker/prompts/1-analysis.md) (예정)
    - [2-visuals.md](file:///c:/Users/%EA%B9%80%EC%95%88%EA%B3%BC%20%EC%82%AC%EB%AC%B4%EC%8B%A4%20-1/Desktop/omadbasecamp/landingpage-maker/prompts/2-visuals.md) (예정)
    - [3-implementation.md](file:///c:/Users/%EA%B9%80%EC%95%88%EA%B3%BC%20%EC%82%AC%EB%AC%B4%EC%8B%A4%20-1/Desktop/omadbasecamp/landingpage-maker/prompts/3-implementation.md)
- **수정 용이성**: 프롬프트의 로직을 수정하고 싶다면 `prompts/` 내의 파일만 고치면 됩니다.

## 3. 제작 프로세스 (Antigravity와 협업)
1. **분석**: 타겟과 혜택을 입력하여 전략을 도출합니다.
2. **비주얼**: 이미지 생성 AI용 프롬프트를 생성하고 이미지를 준비합니다.
3. **구현 (핵심)**: 
    - Antigravity에게 `prompts/3-implementation.md` 내용을 복사해 주거나, 해당 파일을 읽게 합니다.
    - Antigravity가 직접 HTML/CSS 코드를 생성하고 결과물을 보여줍니다.
4. **검수**: `knowledge/design-rules.md`의 체크리스트를 바탕으로 AI에게 자가 비평을 시킵니다.

## 4. 지식 관리 전략
- **프롬프트 직접 입력 vs 파일 저장**:
    - **파일 저장 추천 (Knowledge/Prompts)**: 반복되는 규칙, 복잡한 디자인 시스템, 긴 전략 문서는 파일로 저장하여 AI가 참조하게 하는 것이 좋습니다. (프롬프트 길이 절약 및 정확도 향상)
    - **대화 입력**: 그때그때 변하는 구체적인 컨텐츠(이름, 가격 등)만 대화로 전달하세요.

> "에이전트에게 지식을 '소유'하게 하지 말고, 필요할 때 '참조'하게 하세요." - Antigravity
