# 신청 상태와 예외 처리

```mermaid
stateDiagram-v2
  [*] --> SUBMITTED: 신청
  SUBMITTED --> ACTIVE: 선정
  SUBMITTED --> REJECTED: 미선정
  ACTIVE --> CONTENT_SUBMITTED: 제출
  CONTENT_SUBMITTED --> REVISION_REQUESTED: 수정 요청
  REVISION_REQUESTED --> CONTENT_SUBMITTED: 재제출
  CONTENT_SUBMITTED --> COMPLETED: 검수 후 최종 승인
```

대표 경로만 표시했습니다. 방문 선착순은 신청이 성공하면 바로 ACTIVE로 진행합니다. 현재 CampaignApplication.select()도 ACTIVE를 설정합니다. 이전 방식에서 SELECTED로 남은 신청에는 참여 확정 절차가 남아 있습니다.

## 참여자와 업체 화면에 서로 다른 상태가 보일 때

1. 두 화면의 신청 번호가 같은지 확인합니다. 캠페인 하나에는 여러 신청이 있습니다.
2. 참여자의 작업공간을 다시 읽고 신청 상태, 제출 버전, 수정 의견을 나눠 봅니다. 업체 검토와 운영자 최종 승인은 별도 단계입니다.
3. 변경 요청이 충돌하면 현재 입력을 보존하고 최신 버전과 비교합니다. 취소된 신청에서 오래된 화면의 제출 버튼이 동작하지 않는지도 확인합니다.

[선정 담당자](design.md)와 [제출 요청](contracts.md)을 함께 확인하세요.
