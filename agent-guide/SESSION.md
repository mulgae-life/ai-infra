---
name: session
description: ai-infra 레포 현재 상태. 세션 시작 시 다음 작업과 최근 변경 파악용.
last-updated: 2026-11-24 (server-setup 통합, 온프레미스 요청서 반영)
---

# 세션 상태

> 세션 시작 시 현재 상태를 빠르게 파악하기 위한 문서. 갱신은 세션 종료 시. 이력은 색인이라 상세는 `git log`와 커밋 diff에 있다. 압축 전 전문은 `git show 73ad777:agent-guide/SESSION.md`(그 이전은 `cef33a0`).

---

## 작업 관리

| 항목 | 내용 |
|------|------|
| **이슈 트래커** | 별도 도구 없음 (git history + 본 SESSION.md "다음 작업" 표) |
| **원격 레포** | `https://github.com/mulgae-life/ai-infra.git` (`origin/main`) |
| **배포 채널** | `server-setup/sync.sh push`·`llm-serving/sync.sh push` (S3 전체 교체, S3 경로와 EC2 `~/aws`는 예전 이름) → 대상 서버에서 `./sync.sh pull`. 온프레미스는 `PLATFORM=onprem`이라 `pull`이 git |

---

## 다음 작업

| 우선순위 | 작업 | 상태 |
|---------|------|------|
| P1 | **vLLM 0.31 버전업**: 계획서 `.archive/2026-10-19_vllm-upgrade/`(10-19 보관). 개발 서버 빌드·`test 5501` 통과(10-12). 개발계 통과를 운영계와 같게 본다(대표님 10-19). 잔존: S3 `.ruff_cache/`(다음 llm-serving push가 지움), 연쇄 4판 자동 판정 두 경로, 실패 주입 모의 | **완료** |
| P1 | **온프레미스 H200 셋업**: 11-24 서버 구성 요청서(RHEL 9.8, H200 × 4, `/appdata`·`/model`·`/data`) 반영, `aws/`·`on-prem/`을 `server-setup/`으로 통합(`.env` `PLATFORM`). 잔존: GPU 구성(HGX/PCIe) 확인, 실서버 `setup-onprem.sh` 첫 실행, RHEL Docker의 `apparmor=unconfined` 무시 여부, pip 오프라인 실측 | 스크립트 ✅, 실서버 대기 |
| P1 | **운영계 반영 (`gemma-4` 별칭·정체성 프롬프트 + 31B 전환)**: 31B 본체 S3 반입 → `push` → 운영계 `pull` → 인스턴스·게이트웨이 **둘 다** 재기동(별칭·fingerprint 반영). MTP를 꺼서 drafter는 불필요. 10-12 개발 서버에서 `prd-gemma`(31B) 기동·`test 5501` 통과로 완료 처리(10-19). `/v1/models`의 `gemma-4` 별칭을 따로 본 기록은 없음 | **완료** |
| P1 | **:5015 게이트웨이 프로파일**: 뒤는 Qwen3.8-27B-FP8 TP2·gmu 0.9·max_len 262144(10-19 65536에서 상향), overload 20/40. 장문 실측 완료(25.6만 토큰 비스트리밍 167초, 정답). 부하 초과 시 대기 300초 뒤 429(`queue_timeout`/`queue_full`, "서버가 바쁩니다")는 설계대로의 혼잡 거절로 정리(대표님 10-20, vLLM 오류 0건). 잔존: 채팅 서비스가 429 JSON을 화면에 띄우는지·클라이언트 타임아웃 > 300초인지 | **완료** |
| P1 | **MTP 벤치**: 모든 Gemma·Qwen 인스턴스 MTP 끔(10-08·10-09). 다시 켜는 조건은 #46088 수정 확인. 잔존: acceptance/TPOT 사내 벤치(`agent-guide/docs/slm_research/topics/mtp.md` §5) | 벤치 잔존 |
| P1 | **모델 간 속도 매트릭스**: `./start.sh speed [name\|all]`. 26B-A4B 6행 확보. 잔존: 31B·Qwen 풀 매트릭스로 3모델 비교 | 부분 완료 |
| P1 | **스크립트 이름 변경 서버 전환**: push 직후 연구계·개발계·운영계에서 한 번만 옛 `./start.sh pull`(`~/aws`, `/workspace/llm-serving`) → llm-serving은 `chmod +x sync.sh`. 이후 `./sync.sh pull` | Todo |
| P1 | `llm-serving/sglang/` 디렉토리 골격 (운영 가이드 + 런처 + 설정 + 테스트) | Todo |
| P1 | **STT 한국어 실측**: Whisper-large-v3 1순위(+한국어 fine-tune 트랙) 채택. `test_stt.py`(WER/RTF/정성)로 실측 확정 | 의사결정 ✅, 실측 대기 |
| P2 | **Jev 방식 후속**: 결과 `agent-guide/docs/slm_research/topics/jev-probe.md`(정확도는 같은 수준, 처리량이 초당 6~9건에서 막힘). ① TP1 A/B(서빙 설정 변경이라 대표님 결정) ② 업무 문항 600개를 Jev API로 풀기(외부 전송이라 대표님 확인) | 실측 ✅, 후속 결정 대기 |
| P2 | **Qwen3.8-Flash-Next 교체 (`nvidia/Qwen3.8-Flash-Next-NVFP4`)**: 조사 `.archive/2026-10-20_next-nvfp4-조사/`. thinking ON이면 Next 우세, OFF면 27B와 비슷, 한국어 근거 없음. L40S×2는 n-gram 임베딩 CPU 이관·MTP 끔 전제로 장당 가중치 37.4~37.9GiB라 256K 불가. 재개 조건: 디스크 133GB 여유(EBS 확장 불가, 대표님 10-20) | 보류 |
| P2 | **26B-A4B MTP 튜닝**: acceptance 32~47%(31B 70~85%). 동시성 4+ 실측 후 낮으면 `num_speculative_tokens 4→2` 또는 MTP off A/B. 10-09 MTP를 껐으므로 다시 켤 때 한다 | 보류 |
| P2 | **PII NER 고도화 (보류, PII 미사용 중)**: 재사용 전 필수 🚨 512 토큰 초과 청킹(현재 500 → fail-open 무검사/fail-closed 차단) · 마이크로 배칭 · replica 스케일아웃 | 보류 |
| P2 | **PII 가드 운영 적용 (보류)**: 운영계 :5501 실기동 · 실데이터 recall 게이트 · 스트리밍 progressive buffer · 이미지 OCR PII · `PII_AUDIT_SALT` 확인. 설계 `agent-guide/plans/pii-dlp-gateway.md` | 보류 |
| P2 | **비PII qwen 대칭 보강**: 부가 포트는 필요할 때 대표님이 띄우고 알려 주기로 해 상시 구성으로 두지 않는다(10-26) | 종료 |
| P2 | **`prd-gemma` vLLM host 정리**: `host: 0.0.0.0`이라 :7070 외부 노출. 방화벽 7070 차단 확인 또는 127.0.0.1 통일 | Todo |
| P2 | **STT 동시 N 세션 전환**: voxtral gmu 0.35→0.40~0.50, max_num_seqs 1→2~4 + 게이트웨이 overload 동기 상향. 동시 stream 목표 결정 후 | Todo |
| P2 | **운영계 STT 의존성**: 음성 패키지는 0.31 이미지에 들어감(10-12 확인). 잔존: Voxtral 17GB S3 경유 `/models/STT/` 동기화. STT 미사용 | 보류 |
| P2 | **RTX PRO 6000 이전 후 fused MoE 튜닝**: `benchmark_moe.py`로 config json 생성 → site-packages 배치. 트리거: 운영 환경 셋업 완료 | Todo |
| P2 | **wrapper/logging.sh 가이드 보강**: STT/VLLM OPS 가이드에 본체/wrapper 구조 + `logging.sh` S3 카운트 sync 섹션 | Todo |
| P3 | `agent-guide/` MCP 도구 섹션 채우기 | Todo |

---

## 최근 세션

| 날짜 | 한 일 |
|------|------|
| **11-30** | 스크립트 이름을 역할대로: `setup-ec2.sh`→`setup-aws.sh`, `setup-host.sh`→`setup-onprem.sh`, 배포용 `start.sh`→`sync.sh`(server-setup·llm-serving 루트). 08-10 llm-serving `sync.sh`→`start.sh` 통일을 되돌림(서비스 제어 `start.sh`와 혼동, 대표님) |
| **11-24** | 온프레미스를 서버 구성 요청서(RHEL 9.8, H200 × 4, `/appdata`·`/model`·`/data`)에 맞춤 `71d8e88` · 연구 gemma 게이트웨이 5015 직접 `94c7fbf` · `aws/`·`on-prem/`을 `server-setup/`으로 통합, `.env` `PLATFORM`(aws\|onprem)으로 구분 `3f88e09` · `.env.*.example` 양식 3종 `68d61b6` · `.env.dev`를 `.env.research`(연구계)로 개명, 개발계·운영계는 `.env.prd` 공용 |
| **10-26** | 문서 정합: PROJECT 트리(on-prem·aws 파일)와 :5015 구성(qwen 직접)을 실제에 맞춤 · 서빙 문서를 연구 :5015·개발/운영 :5501 기준으로 범용화해 :5016·:5502 서술을 걷어냄(대표님). 설정 파일은 그대로 둠 |
| **10-23~24** | 로컬 cfd를 CUDA 13.4.3으로 전환(호스트 드라이버 R615 이상)하고 비밀번호는 빌드 비밀값, /tmp는 호스트 마운트로 바꿈 `83ffb31` · 재빌드 점검에서 numba-cuda 0.30.4가 NumPy 2.5의 `np.row_stack` 제거로 깨져 numpy<2.5 고정, Playwright 브라우저를 공용 경로로 `6fc7bad` · numba·numba-cuda·cupy 판 고정(홈의 torch cu132 등과 검증된 조합), 새 이미지에 기존 홈을 붙여 GPU 시험 통과 `928960f` |
| **10-20** | :5015 게이트웨이 대기 한도 180→300초·재기동 `9c75eea`(코드는 10-10 커밋과 동작 같음 확인). 부하 중 429는 "미해결"로 봤다가 혼잡 거절은 정상 동작으로 정리(대표님). 대기열 새치기 의심(`AdmissionController`)은 자원 확보 시 혼잡이 줄어 따로 다루지 않음 · Next NVFP4 품질 조사(infra-codex 교차 검증)는 디스크 부담으로 보류. "thinking OFF에서 Next 불안정"은 원문이 `medium` 사례라 철회 |
| **10-19** | vLLM 0.31·운영계 31B 전환 완료 처리(개발계 통과 = 운영계, 대표님) · :5015 27B 컨텍스트 65536→262144 `9d2e64b`, KV 68.3만 토큰(동시 2.6건)·20만/25.6만 토큰 바늘 찾기 정답 · Next는 `nvidia/Qwen3.8-Flash-Next-NVFP4`로 정함(0.31 PLE 로더가 fp8 PLE·ModelOpt만 받아 AutoRound·AWQ 탈락). "Next 128K 안정적"은 활성화 몫 실측 후 철회 |
| **10-16** | API 가이드를 연구계·개발/운영계 두 벌로 분리, 0.31 에러 코드 실측 정정(422가 아니라 400) `0bb6abb` · Gemma 4 API 초보자 가이드 PPT(AI Studio 무료, v1·v2 디자인 13장) `8867910`·`0ea3076`. 신규 프로젝트는 결제 연결 전 403이 나서 가이드 오류 표에 넣음. 캡처용 키·클라우드 프로젝트는 삭제 |
| **10-12** | 개발 서버 0.31 반영(대표님) · 공식 이미지의 NCCL 덮어쓰기로 `pip check`가 원래 실패해 설치 전후 비교로 `21c0c68`(시험장은 PyPI 설치라 못 잡음) · 절차서 `restart && test` 분리 `21c0c68` · 이미지 기준을 해시로 `e93b352`(개발 서버 S3 쓰기 불가) · 문서 정합. `max_num_seqs` 판정은 스케줄러가 자체 조절해 관문에서 뺌 |
| **10-10** | 인스턴스 0.31 정렬·연구계 0.31 전환 `a7cf66c` · 게이트웨이 추론 규칙(effort를 주면 켬, `enable_thinking`이 우선, `none`은 끔) `0eee4cb`. "effort는 강도만"은 내 하위 호환 판단이라 대표님이 뒤집음 · P5 문서·휠 정리를 앞당김 `e9608b6` · 부하 시험이 빈 답 HTTP 200을 성공으로 세던 것 수정 `e9608b6`. 원인은 "약 250자" 지시로 글자를 세다 상한 도달(temperature 0 반복 가설은 틀림) · S3 push(대표님), push 제외 규칙이 최상위 캐시를 놓쳐 보강 `73ad777` |
| **10-09** | vLLM 0.31 P2·P3: 정식 이미지 전환 `bbaae21` · A/B 도구·판정표 `f40fdfc` · 운영 Gemma MTP 끔 `89d4899` · env·빌드 확인·버전업 절차 `2ba83cb`·`ce56d2c` · 인스턴스 `fp8_per_tensor` 정렬 · 연구계 가상환경 `~/venvs/vllm-0.31` 전환(`~/.local` nightly는 임베딩 :8020용) · SSH 한글 로케일 `44722eb`. 연구계 Gemma `fp8` 유지 계획은 뒤집음, 옛 게이트웨이가 effort 수정 전 코드라 재기동, 공백 반복은 "모델 습관"이 아니라 "공통 출력 이상"으로 정정 |
| **10-08** | vLLM 0.31 계획서 `db11b7e` · Qwen MTP 끔 `1d097b7` · 정체성 문구 기본값 비공개 `de23caf` · 시험장 0.31 예행 설치 |
| **10-07** | 레포명 `docker` → `ai-infra` `c009f48` · 안내 오류 2건 `cef33a0`. GUIDE의 "서빙은 네임스페이스 밖"은 틀려서 정정 |
| **10-06** | Jev 조사 + `slm_research/`를 `models/`·`topics/`·`sources/`로 개편 `5557317` · `slm_research/`를 `agent-guide/docs/`로 옮겨 배포 범위 밖에 두고 `start.sh` 제외 규칙 삭제 `11d7420` · Jev 방식 실측(Qwen3.8 FP8 대 Jev) `6f9550b` |
| **09-15** | 운영 배포분 주석 어조 정리 + `slm_research/` S3 제외 `298b04c`. 보안 검토 범위는 GitHub 공개 여부가 아니라 운영 서버로 가는 것(대표님 확정) · 정체성 프롬프트는 유지 · `on-prem/`은 `aws/`보다 뒤처지지 않음 |
| **09-14** | 데탑 수동 설치 도구를 Dockerfile에 고정 `c3a6976` · SSH 호스트 키 영속화 `d436e87` · `my-docker-server/SETUP_GUIDE.md` `6ffb11d`. 잔존: Tailscale로 옮기면 공유기 5000/5010 포워딩 폐쇄 가능, 컨테이너 `btmp` 수동 truncate |
| **09-11** | 데탑 SSH 간헐 거절(공인 포트 브루트포스가 `MaxStartups` 점유) 대응 — sshd 강화 + `DOCKER-USER` rate-limit `ssh-guard` `b3fa543`. 첫 임계값 15/60s는 봇이 바로 아래에 머물러 무효라 20/600s로 바꿈 |
| **09-04** | `prd-gemma` 26B-A4B → 31B 덴스 + gemma 4종 gmu 0.9·max_len 65536 정합 `474b890`(`prd-pii-gemma`의 옛 gmu 0.8 근거는 못 찾음) · `aws s3 sync`가 크기·시각만 비교해 갱신분을 건너뛰던 것을 `pull --exact-timestamps`로 해결 `37782ce` |

## 이전 세션 (압축)

| 기간 | 요약 |
|------|------|
| 08-28 | `on-prem/` 신설 — RHEL 10 H200 호스트 셋업 + 폐쇄망 준비 점검 `f9c1012` |
| 08-18~20 | Qwen3.8-27B-FP8 교체 `5a8fd1b` · 멀티모달 프리필 OOM 대응 `d2a3af8`·`b068ab9` · 한국어 비교·Qwen3.8 조사 `6e5848d`·`a01b97b` · API 모델명 `gemma-4` 고정 + 호환 계층 `9c7597a` · 정체성 프롬프트 주입 + fingerprint 고정 `00a48c7`. system 메시지를 맨 앞에 새로 끼우면 Qwen 템플릿이 400을 내서 기존 system에 병합하는 방식으로 바꿈 |
| 08-10 | `start.sh` QA 명령 3종 + S3 배포 진입점을 `start.sh`로 통일 + `aws/.env` 환경별 원본 분리 `5c77f3d`·`0db5427`·`0d2d82e`. `push --dryrun`이 삭제(`aws s3 rm`)는 실제로 실행할 뻔해 `--dryrun`을 삭제에도 전달 |
| 07-21~22 | 전 서빙 절단 복구 + Gemma 26B-A4B 전환 + `download` 명령 + `${model}-assistant` 치환 + NER 스레드풀 `c78b259`~`5fe1d5d` · 가이드 문서 정합, STT 포트 정정, 연구계 IP 변경 `f55374d`·`a22b71f` |
| 06-05~09 | PII/DLP 토폴로지 적용(프록시가 :5015 인수) `295ce8c` · PII 우회 차단·스트리밍 fail-closed `b1e33a6`·`1270baa`·`eaeecb6` · 한국어 PII 모델 재조사(현 구성 유지) `3c23160` · yaml 주석 슬림화 + `_SCHEMA.txt` 분리 `de734ce` |
| 05-12~27 | MTP 도입 · STT 의사결정(Whisper-large-v3 1순위), wrapper화, 단일 게이트웨이 5017 · Gemma 31B 실기동(TP2) + `tests/`·`speed_test.py` · `user.sh --extra-ports` · `start.sh logs` |
| 04-29~05-04 | 레포 3-디렉토리 재편 + agent-guide 초기화 · 게이트웨이 자동 디스커버리, `start.sh` 견고성, code-server 제거 · `AdmissionController`(429) + STT Voxtral 페어 |
