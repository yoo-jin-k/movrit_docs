# 운영자 문의 답변이 404일 때

운영자 목록은 GET /api/inquiries/admin입니다. 이전 웹 요청은 이 목록 주소에 문의 번호와 answer를 붙여 서버의 수정 경로와 달랐습니다. 웹 요청 모듈에서 목록 전용 구간을 제거했습니다.

## 같은 문의 번호로 재현하기

1. 시험 회원으로 POST /api/inquiries를 호출해 문의를 만듭니다. category, title, content를 입력하고 응답의 id를 보관합니다.
2. 운영자 목록에서 같은 id를 찾고 아래 요청을 보냅니다. 42는 가상의 문의 번호입니다.

```http
PATCH /api/inquiries/42/answer
Content-Type: application/json

{"answer":"제출 내역에서 최신 검토 결과를 확인해 주세요."}
```

3. 응답의 status가 ANSWERED인지 확인합니다. 작성자 계정에서 GET /api/inquiries/mine으로 같은 id와 answer를 대조합니다.
4. 일반 사용자의 덮어쓰기를 거절한 뒤에도 원래 답변이 유지돼야 합니다. 종료 요청은 PATCH /api/inquiries/{inquiryId}/close입니다.

[검증 결과](qa.md)는 격리 환경의 요청 단위 기록입니다. 운영 배포 여부는 별도로 확인합니다.
