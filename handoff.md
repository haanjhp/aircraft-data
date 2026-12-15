# aircraft-data 작업 인수인계

## 대상 저장소

- GitHub: https://github.com/haanjhp/aircraft-data
- 브랜치: `main`
- 원격과 로컬 상태: 동기화됨 (`1b176db`, 작업 트리 clean)
- 주요 워크플로: `.github/workflows/update-reg-type.yml`
- 주요 스크립트: `scripts/update_reg_type.py`
- 테스트: `tests/test_update_reg_type.py`

## 문제와 원인

`Update reg_type.csv` GitHub Actions가 2026-09-17~09-21 사이 반복 실패했다.

1. ATIS 데이터 API 호출이 간헐적으로 45초 시간 초과
   - 호출 URL: `http://atis.koca.go.kr/ATIS/aircraft/statList01.do?AIR_GUBUN=all...`
   - 동일 코드로 성공한 실행도 있어 사이트 전체 장애나 코드의 고정적인 URL 오류로 보이지 않는다.
   - GitHub-hosted runner와 ATIS 사이의 일시적 지연/연결 경로 문제 가능성이 높다.
   - 기존 코드는 45초 timeout, 3회 시도, 2초/4초 backoff 후 즉시 실패했다.

2. ATIS 응답에 등록기호(`REG_SNO`)가 빈 행이 포함
   - 확인된 응답은 908행 중 마지막 1행이 등록기호 없이 반환됐다.
   - 기존 검증은 빈 등록기호가 하나라도 있으면 전체 게시를 중단했다.
   - 이는 ATIS 응답의 데이터 품질 문제이며 네트워크 timeout과 별개의 실패 원인이다.

## 적용한 수정

커밋 `8380c29` (`fix: tolerate malformed ATIS rows and transient timeouts`)

- ATIS 전용 재시도 정책 추가:
  - 최대 4회 시도
  - 재시도 대기: 30초, 90초, 180초
  - 기존 요청 timeout은 45초 유지
- 요청 로그 개선:
  - HTTP 상태, 헤더 수신 시간, 본문 읽기 시간, 응답 바이트 수 기록
  - 실패 시 `connect/headers`, `read body`, `decode JSON` 단계와 경과 시간 기록
  - URL 또는 서비스 키는 로그에 노출하지 않음
- ATIS 행 정제:
  - `REG_SNO`가 없는 행은 제외하고 경고 출력
  - 누락 행이 3개 이하일 때만 계속 진행
  - 4개 이상이면 게시 거부
  - 이후 기존의 최소 행 수(800), 빈 등록기호, 중복 등록기호 검증을 유지
- 워크플로 job timeout을 15분에서 25분으로 확대
- 단위 테스트를 3개에서 8개로 확장
  - 본문 읽기 timeout과 커스텀 backoff
  - retry delay 검증
  - 빈 등록기호 1행 제외
  - 누락 행 다수 거부
  - 기존 행 수/중복 검증 유지

## 검증 결과

- 로컬 단위 테스트: `Ran 8 tests ... OK`
- 실제 ATIS 읽기 검증:
  - HTTP 201
  - 헤더 약 0.8초, 본문 약 1.5초
  - 908행 수신
  - 등록기호 없는 1행 제외
  - 907행 최종 검증 통과
- 성공한 GitHub Actions 실행:
  - https://github.com/haanjhp/aircraft-data/actions/runs/35681966591
  - 모든 단계 성공
  - ATIS 907행, ODCloud 143행, `unmatched=0`
  - 커밋 및 push 성공
- 자동 생성 데이터 커밋:
  - `1b176db` (`chore: update aircraft registration data`)
  - `reg_type.csv` 907행
  - `reg_type_meta.json`의 `rowCount`도 907
  - 빈 등록기호 0개

## 현재 상태

- `origin/main`과 로컬 `main`은 `1b176db`에서 일치한다.
- 현재 수정은 이미 GitHub에 반영되어 있다.
- 최신 실행이 성공했지만, ATIS 서버 자체의 지연을 제거한 것은 아니다. 다음 실행에서 재시도 경로가 실제로 사용되는지 로그를 관찰할 수 있다.

## 다음 담당자가 확인할 것

1. 다음 예약 실행에서 아래 로그를 확인한다.
   - `ATIS request attempt ... succeeded`
   - `headers=...`, `body=...`, `bytes=...`
   - `ATIS skipped ... rows without a registration`
2. 시간 초과가 반복되면 실패 단계가 `connect/headers`인지 `read body`인지 구분해 ATIS 측 또는 GitHub runner 네트워크 문제로 보고한다.
3. 누락 행이 4개 이상으로 늘어나면 현재 정책상 게시가 중단된다. 이 경우 ATIS 응답 원인을 먼저 확인하고 임계값을 완화하지 않는다.
4. 기존 `reg_type.csv`를 보존하는 것이 중요하므로, ATIS 장애 시 오래된 데이터를 새 데이터처럼 커밋하도록 바꾸지 않는다.
5. 수동 실행 명령:

   ```bash
   gh workflow run update-reg-type.yml --repo haanjhp/aircraft-data --ref main
   gh run list --repo haanjhp/aircraft-data --workflow update-reg-type.yml --limit 5
   gh run view <RUN_ID> --repo haanjhp/aircraft-data --log-failed
   ```

## 관련 과거 작업

별도 저장소 `haanjhp/flight-route-data`에서도 Firestore 집계 액션을 수정한 이력이 있으나, 이 인수인계 문서의 대상은 `aircraft-data`이다. 두 저장소의 원인과 수정은 서로 다르다.

