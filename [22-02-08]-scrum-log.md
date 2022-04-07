## 2022-02-08 Scrum

### Scrum Rule
- 어제 한 일, 오늘 할 일, 이슈를 간단히 공유해주세요.
- 이슈란에는 아래 내용을 적어주세요.
    - 계획했던 일이 진행되지 못한 이유
    - 막히는 것이 있거나 고민이 있는 사항 등

---
## 참석자
@suhyun, @Seorin, @LeeMuWon, @Yiseoyoon, @castlemin

## 어제 한 일
- [X] 서비스 기획안 준비 @suhyun, @Seorin, @LeeMuWon, @Yiseoyoon, @castlemin

## 오늘 할 일
- [X] 서비스 결정 (Due date: 2022-02-08) @suhyun, @Seorin, @LeeMuWon, @Yiseoyoon, @castlemin
- [X] Docker 개발서버 초기세팅 (Due date: 2022-02-08) @LeeMuWon, @Yiseoyoon, @castlemin
- [ ] 페이지 플로우 및 UI 구상 (Due date: 2022-02-09) @suhyun, @Seorin, @LeeMuWon, @Yiseoyoon, @castlemin

## 이슈 (막히는 것 & 고민 사항)
- X

## 기타 (이외에 프로젝트 관련 언급된 내용)
- 핵심 기능(피팅룸) 플로우

    1. 회원가입(이름, 닉네임, 비밀번호, 회원가입시 피팅사진 입력하기(건너뛰기 가능)) → 로그인
    2. 피팅할 사진 (몸사진) / 피팅하고 싶은 (옷 사진) 입력하기(URL로 입력할것인가? jpg로 입력할 것이냐?)
    3. 몸사진 + 옷사진 피팅한 결과 보여주기 & 저장하기(유저가 저장할 수 있도록)
    4. 메인화면으로 돌아가기  
  <br>
- Sprint 단위로 진행하며 첫 sprint는 다음과 같음

    1. 클라이언트에서 서버로 이미지 전송 (request)
    2. 기존 모델(PF-AFN)으로 결과물 도출
    3. 서버에서 클라이언트로 결과물 전송 (response)
    4. 클라이언트에서 결과물 반환