# Rutter

> The shared sailing directions of Followingseas — read by humans and AI alike.

해도(海圖)가 귀하던 시절, 항해사들은 선배들이 물길·위험·입항법을 손으로 적어 물려준 **항로 지침서(rutter)** 에 의지해 바다를 건넜습니다. Rutter는 Followingseas 조직의 그 지침서입니다 — **사람과 AI 에이전트가 함께 펼쳐 보는** 규약과 지도를 담습니다.

## 이 저장소가 담는 것

| 구역 | 내용 |
|------|------|
| `rutter.yaml` | 패키지 manifest — 이름·버전·scope·values·adapters 선언 |
| `docs/conventions/` | 항로 규칙 — 문서 작성, 저장소 위생 등 조직 공통 규약. **Pilot이 각 저장소에 합성해 내려보내는 대상** |
| `docs/maps/` | 연안 지도 — 프로젝트 맵, 저장소 인덱스 등 조직을 조망하는 참조 문서. 개별 저장소 작업에 필요한 규약이 아니므로 **합성 대상이 아니며, 이 저장소에서 직접 읽는다** |
| `policies/` | 기계 검증 가능한 정책(PolicySet) — 문서, 브랜치 이름, 커밋 메시지 언어. rule id·level·statement·rationale·checks |
| `defaults.yaml` | 패키지 기본 values — 프로젝트별 values가 덮어쓴다 |
| `CLAUDE.md` | AI 승무원의 진입점 — AI 에이전트가 조직 저장소에서 작업할 때 따라야 할 지침의 시작점 |

## 원칙

- **사람과 AI가 같은 지침서를 본다** — 문서는 사람이 읽기 좋게 쓰되, AI 에이전트가 그대로 따를 수 있을 만큼 구체적으로 쓴다
- **규칙에는 이유를 남긴다** — 왜(Why) 없는 규칙은 지켜지지 않는다. 각 규약에는 배경을 함께 적는다
- **지도는 현행을 반영한다** — `docs/maps/`는 조직의 현재 상태를 그린다. 낡은 지도는 좌초를 부르므로, 구조가 바뀌면 지도부터 고친다

## 사용법

- **사람**: 조직에서 작업을 시작하기 전 `docs/conventions/`를 읽고, 길을 잃으면 `docs/maps/`를 펴세요
- **AI 에이전트**: `pilot apply`가 `docs/conventions/`와 `policies/`를 각 저장소의 `CLAUDE.md`·`AGENTS.md`로 합성해 내려보냅니다. 규약 충돌 시 개별 저장소의 지침이 우선합니다
- **조망 지도(`docs/maps/`)** 는 각 저장소로 내려보내지 않습니다 — 개별 저장소 작업에 필요한 규약이 아니라 조직 전체를 보는 참조 지식이라, 필요할 때 이 저장소에서 읽습니다

## 상태

초기 구축 중입니다. 규약과 지도가 채워지는 대로 이 README의 목차가 갱신됩니다.

- `rutter.yaml` — Pilot이 읽는 패키지 manifest
- `docs/maps/projects.md` — 조직 저장소 조망 지도
- `docs/conventions/documentation.md` — 문서 작성 규약
- `docs/conventions/shipshape.md` — 저장소 위생(repo hygiene) 규약
- `policies/core.yaml` · `policies/git.yaml` — 기계 검증 가능한 조직 정책(PolicySet)

## Pilot으로 사용하기

이 저장소는 [Pilot](https://github.com/followingseas/pilot)이 읽는 **레퍼런스 rutter 인스턴스**입니다. 프로젝트가 어디에 클론돼 있든 이 지침서를 AI 에이전트에 연결할 수 있습니다.

```bash
pilot connect https://github.com/followingseas/rutter --id followingseas
cd <어느 프로젝트든>
pilot context                    # 적용 규약 확인
pilot init --source https://github.com/followingseas/rutter   # 선언 파일 생성·연결 후 적용(apply)
pilot apply                      # 재적용 — lock·revision 기록
pilot diff                       # dry-run 렌더
```

자기 조직의 rutter를 만들려면 이 저장소의 구조와 `rutter.yaml`을 본보기로 삼으면 됩니다.

---

<sub>Part of <a href="https://github.com/followingseas">Followingseas</a></sub>
