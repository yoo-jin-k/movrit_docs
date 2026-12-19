# 운영자 문의 답변이 404일 때

**문제 상황**  운영자는 문의 목록을 볼 수 있었지만 답변을 저장하면 서버가 요청한 주소를 찾지 못해 404 오류를 반환했습니다.

**원인**  웹에서 목록 조회 주소인 `GET /api/inquiries/admin`에 문의 번호와 `answer`를 붙여 `PATCH /api/inquiries/admin/{id}/answer`로 요청했습니다. 답변을 저장하는 주소에는 `admin`이 들어가지 않습니다.

**해결 방법**  목록을 가져오는 주소는 유지하고 답변을 저장할 때만 `PATCH /api/inquiries/{id}/answer`를 사용하도록 고쳤습니다. 답변 권한은 서버에서 검사합니다.

**검증 결과**  테스트 환경에서 운영자가 저장한 답변을 문의 작성자가 다시 조회했습니다. 두 요청 모두 성공했고 답변 내용과 상태가 일치했습니다. 일반 회원이 답변을 덮어쓰려는 요청은 거절됐고 기존 답변은 그대로 남았습니다.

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
