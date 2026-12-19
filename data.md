# 신청 시점 정보와 방문 통계

## 신청 뒤 프로필이 바뀌는 경우

현재 채널 정보와 신청 당시의 지표를 구분합니다. V25에는 신청 시점 지표를 보존하는 변경이 있습니다. 신청 뒤 원본 프로필을 수정했을 때 기존 신청의 심사 기준이 바뀌지 않는지 확인합니다. 추가 질문의 문구 보존은 별도 검증 대상입니다.

## 방문 기록

V28에서 `site_visit`이 추가됐습니다. 웹이 `POST /api/visits`로 방문을 보내면 운영자는 `GET /api/admin/visit-analytics`에서 통계를 확인합니다. 방문자와 세션은 각각 별도 키를 쓰며 로그인한 방문은 회원과 연결할 수 있습니다.

| 조회 방식 | 확인할 인덱스 |
| --- | --- |
| 기간별 방문 | created_at |
| 세션별 이동 | session_key, created_at |
| 회원, 캠페인별 방문 | 각 식별자가 있는 행에 한해 식별자와 created_at |

2026년 11월 자료의 V27은 당시 기준입니다. V28 파일이 저장소에 있는 것만으로 운영 DB 적용을 확정할 수 없습니다. 만료된 인증으로 익명 재전송이 발생하면 실제 집계가 한 번인지 확인합니다.

## 신청 한 건을 따라가는 관계도

```mermaid
erDiagram
  collaboration_campaign ||--o{ campaign_application : receives
  influencer_profile ||--o{ campaign_application : applies
  campaign_application ||--o{ campaign_content_submission : submits
  campaign_content_submission ||--o{ campaign_content_link : contains
  campaign_content_submission ||--o{ campaign_content_metric : measures
```

신청 단위로 검토할 때는 캠페인 번호만으로 제출물을 찾지 않습니다. 신청 번호로 제출물을 찾은 뒤 연결된 링크와 성과 기록을 읽습니다. 이 그림은 주요 참조 방향을 설명하며 개별 유일성 제약은 마이그레이션에서 확인합니다.

| 버전 | 변경 목적 | 검증할 내용 |
| --- | --- | --- |
| V25 | 신청 당시 지표 | 이후 프로필 변경이 심사 근거에 영향을 주는지 확인합니다. |
| V26 | 작성 보조 사용량 | 견본과 실제 호출이 구분되는지 확인합니다. |
| V27 | 연장 요청 일수 제한 | 허용 범위의 양 끝과 범위 밖 요청을 검사합니다. |
| V28 | 방문 기록 | 재전송과 시간대 경계에서 중복 여부를 대조합니다. |
