<div align="center">

# RefuteRx

### 자기반박형 가설 검증 에이전트 · Self-Refuting Hypothesis Verification Agent

**가설을 생성하는 데 그치지 않고, 가설을 _반박_ 해서 살아남은 근거 경로만 채택한다.**

지식그래프(KG) 위에서 약물 재창출 가설을 능동적으로 반증하고, 모든 판단을 추적 가능한 근거 경로로 남기는 멀티에이전트 시스템.

![status](https://img.shields.io/badge/status-예선_기획-blue) ![field](https://img.shields.io/badge/분야-1_가설생성·검증_×_3_규제-6E56CF) ![stack](https://img.shields.io/badge/stack-KG_·_GraphRAG_·_LLM_Agents-127B6E) ![competition](https://img.shields.io/badge/JUMP_AI-4th-1A2430)

<img src="assets/architecture.svg" width="820" alt="RefuteRx 아키텍처" />

</div>

---

## 문제 — 신약개발의 진짜 병목

신약 하나에 평균 **10~15년, 1~2조 원**, 임상 성공률은 **약 10%**. 실패의 상당수는 임상 2상 유효성 부족, 즉 **잘못된 타겟-질병 가설**에서 나온다.
→ 비용 절감의 핵심은 "좋은 가설을 많이 만드는 것"이 아니라 **틀린 가설의 조기 사망(fail fast, fail cheap)**.

그러나 기존 AI 가설 생성기는:

| 한계 | 설명 |
|---|---|
| **검증 부재** | 생성만 잘하고 참/거짓은 사람이 검토해야 함 |
| **환각(Hallucination)** | 존재하지 않는 유전자-질병 관계·가짜 논문을 근거로 제시 |
| **불투명(Black-box)** | "왜 이 가설?"에 답 못 해 규제·임상에 못 씀 |

---

## 핵심 아이디어 — Self-Refutation

칼 포퍼의 **반증주의(falsifiability)** 를 멀티에이전트로 구현한다.

> 전담 **Refuter(반박) 에이전트**가 KG와 문헌에서 반증 근거를 능동적으로 탐색해 가설을 **공격**한다.
> 여러 라운드의 반박을 **방어해 낸 가설만 생존**하며, 모든 판단은 KG 상의 **근거 경로(evidence path)** 로 추적 가능하게 남는다.

반박은 세 방식으로 이루어진다:
1. **KG 기반 모순 탐색** — 가설과 배치되는 경로가 그래프에 있는가?
2. **근거 부재 탐색** — 뒷받침하는 다중홉 경로가 실재하는가?
3. **문헌 반례 탐색** — 상반된 연구·실패 임상이 있는가?

---

## 아키텍처 — 7개 에이전트

```
입력(희귀질환) → A1 생성 → A2 근거수집 → [A3 반박 ⇄ A4 검증] → A5 순위 → A6 규제리스크 → A7 총괄 → 생존 가설 + 근거경로
                                              ↑ 최대 3R + 중재        ↺ A7이 A1 전략 개선(self-evolving)
```

| # | 에이전트 | 역할 | 도구 |
|---|---|---|---|
| `A1` | **Generator** | KG missing-link 예측 + LLM으로 가설 후보 생성 | TxGNN, KG 임베딩 |
| `A2` | **Evidence Retriever** | 근거·반례 실검색 + **ID 실재성 검증** | GraphRAG, 벡터RAG, Cypher |
| `A3` | **Refuter** (핵심) | 가설을 죽이려 능동 공격 (모순·부재·반례) | KG 추론, 모순규칙 |
| `A4` | **Verifier** | 반박 방어 여부 판정 → 생존/기각 | 근거 스코어링 |
| `A5` | **Ranking** | Elo 토너먼트로 생존 가설 순위화 | Elo, LLM 판정 |
| `A6` | **Clinical/Reg Risk** | 임상 실패·규제(FDA/식약처) 스크리닝 *(분야 3 융합)* | TxAgent, ToolUniverse |
| `A7` | **Meta-Reviewer** | 근거 리포트 + 기각 패턴 분석 → 전략 개선 | LLM |

**교착 방지**: A3↔A4 공방은 `Max Round=3` + 근거점수 Δ<임계값 조기수렴 + 합의 실패 시 A5·A7 중재. "보류(needs-wet-lab)"도 정직하게 출력.

---

## 지식 계층 — 온톨로지 · KG · RAG

세 기술은 경쟁이 아니라 **분업**한다.

| 계층 | 담당 질문 | 역할 |
|---|---|---|
| **온톨로지** | *말이 되는가* | 개체 표준화 + **is-a 계층추론으로 질의 확장** → 희귀질환 데이터 희소성 완화 |
| **지식그래프(KG)** | *연결되는가* | 약물–표적–경로–질병 **다중홉 근거 경로** + missing-link 예측 |
| **RAG** | *실제로 존재하는가* | **GraphRAG** + **벡터RAG** + **ToolRAG** 하이브리드 |

> **결정론적 ID 가드레일** — LLM이 제시한 근거의 `PMID`·`DOI`·`Ensembl`·`MONDO` ID를 실재 DB와 대조해, **존재하지 않으면 파이프라인 진입 전 폐기**. 환각을 아키텍처 수준에서 원천 차단.

---

## 기술 스택

| 구분 | 사용 |
|---|---|
| **지식그래프** | [PrimeKG](https://github.com/mims-harvard/PrimeKG) (17,080 질병·400만+ 관계), Hetionet |
| **재창출 모델** | [TxGNN](https://github.com/mims-harvard/TxGNN) (zero-shot 재창출 GNN, Nature Medicine 2024) |
| **도구 오케스트레이션** | [TxAgent · ToolUniverse](https://github.com/mims-harvard/ToolUniverse) (211개 도구 + ToolRAG) |
| **KG 백엔드** | [Neo4j](https://neo4j.com) + [llm-graph-builder](https://github.com/neo4j-labs/llm-graph-builder), Cypher |
| **온톨로지** | MONDO · ChEBI · Gene Ontology · HPO · UMLS |
| **근거 DB** | Open Targets · ChEMBL · PubMed · ClinicalTrials.gov |
| **에이전트/LLM** | LangGraph + 오픈 LLM (Qwen / Llama / DeepSeek-R1) |
| **화학** | [RDKit](https://www.rdkit.org) |

---

## 평가 (Evaluation)

- **Positive**: cut-off 이후 승인·임상성공한 희귀질환 재창출을 정답으로 한 **시간 분할(temporal split)** hold-out
- **Negative**: ClinicalTrials.gov 철회·실패 재창출(교차질병) → "틀린 가설을 죽이는가" 정량 검증
- **지표**: `Recall@K` · `MRR` · **반박 정확도** · **환각률** · **근거 추적성** · 자가수정 성공률
- **Baseline**: 순수 LLM · 텍스트 RAG · TxGNN 단독 대비 **환각↓ · 반박정확도↑** 입증

---

## 로드맵

- [x] 문제 정의 · 주제 확정
- [x] 아키텍처 설계 · 예선 제안서
- [ ] PoC: PrimeKG 서브그래프 + 소수 희귀질환 클러스터 end-to-end
- [ ] Refuter↔Verifier 반박 루프 + ID 가드레일 구현
- [ ] Evaluation 파이프라인 (temporal split)
- [ ] 본선: 전체 KG 확장 + 실시간 반박 시각화 데모

---

## 연구 윤리

- AI 상호작용(프롬프트·모델·설정) 로그 기록·공개 — **투명성**
- 모든 인용은 실재 ID 백링크 보장 — **환각/위조 차단**
- 재창출 대상은 승인 약물로 한정, 유해물질 합성 배제 — **안전성**
- 결과에 "AI 예측이며 실험 검증 필요" 명시, 최종 책임은 연구자 — **책임**

---

## 대회

**제4회 인공지능(AI) 신약개발 경진대회 (4th JUMP AI, `fourth.py`)**
주최 보건복지부 · 주관 한국보건산업진흥원 / 고려대 의대 / 한국제약바이오협회

- 선택분야: **분야 1 (자율형 가설 생성·검증)** + 분야 3 융합
- 예선 제안서 마감: **2026-08-07**

---

## 팀

| 이름 | 역할 |
|---|---|
| *(작성 예정)* | *(작성 예정)* |

## 라이선스

TBD *(대회 규정: 제출물 지식재산권은 참가팀 귀속)*
