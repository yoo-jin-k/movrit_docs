# 신청과 제출 API 예시

## 신청 자격

`GET /api/campaigns/{campaignId}/eligibility`의 canApply와 blockingReasons를 함께 읽습니다. 이메일 확인, 기존 신청, 채널 조건을 구분합니다. 블로그 방문자 수 조건에서 확인하지 않은 값은 CHANNEL_METRIC_UNVERIFIED, 확인 후 24시간이 지난 값은 CHANNEL_METRIC_STALE, 최솟값 미달은 CHANNEL_METRIC_BELOW_MINIMUM입니다. 각각 인증, 갱신, 조건 확인으로 안내합니다.

## 선정

| 주체 | PATCH 경로 | 거절 조건 |
| --- | --- | --- |
| 소유 업체 | /api/campaigns/applications/{applicationId}/select | 운영자 선정 방식이면 403 |
| 운영자 | /api/admin/campaign-applications/{applicationId}/select | 업체 직접 선정 방식이면 403 |

각 경로의 마지막 select를 reject로 바꾸면 미선정 요청입니다. FIRST_COME은 방문형 전용입니다. 다른 참여 방식은 400, 정원 마감은 409입니다.

## 채널별 링크 제출

`POST /api/campaign-contents/applications/{applicationId}/links`의 첫 제출 예시입니다. 주소는 설명용입니다.

```json
{
  "links": [{"channelType":"BLOG","contentUrl":"https://blog.example.com/post/1"}],
  "note":"후기 링크를 제출합니다.",
  "expectedVersion":null
}
```

링크는 1~5개이며 주소당 최대 1,000자입니다. 같은 주소를 중복해서 넣을 수 없습니다. 응답의 contentUrl은 첫 링크이고 links가 전체 목록입니다. 재제출은 기존 목록을 교체하므로 유지할 링크도 함께 보냅니다. 마지막으로 확인한 버전을 사용하고 충돌하면 최신 제출물을 다시 읽습니다.

일정은 서울 현지 시각을 기준으로 합니다. 수정 요청을 받은 재제출에는 일반 제출 기간의 예외가 있으므로 신청 상태부터 확인합니다.
