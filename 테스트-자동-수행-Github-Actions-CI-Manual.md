# `Run Tests` Workflow Manual
> 작성자: 최민준 (PM)

### Q. Workflow가 수행되는 코드는 어디에 있나요?
```
.github/workflows/main.yml
```

***

### Q. Workflow는 언제 수행되나요?
Github에 push가 이루어지는 순간, 자동으로 수행됩니다.

***

### Q. 결과는 어떻게 확인하나요?
> 아래 3가지 방법 중 원하는 방법으로 확인

1. Pull Request 최하단에 아래와 같이 테스트 결과가 표시됩니다. 2개 모두 녹색 Check 표시가 뜨면, 테스트가 모두 성공한 것입니다. (예시: 아래 사진)
    <img width="934" alt="Screenshot 2024-12-01 at 2 09 43 AM" src="https://github.com/user-attachments/assets/2fe95244-4625-4355-91de-90734b940834">
2. Pull Request 페이지에서 Checks 메뉴 클릭해서 결과 확인
3. [Actions 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-10/actions)로 이동해서, 본인이 Push 한 여파로 수행된 Workflow의 결과를 확인할 수 있습니다.
    - 다음 정보들이 표시됩니다. (예시: 아래 사진)
        - 테스트가 수행된 순간의 가장 최근 Commit Name
        - 어떤 브랜치에서 테스트가 수행되었는지
        - Workflow가 시작된 시점, Workflow 수행 소요 시간
    <img width="1042" alt="Screenshot 2024-12-01 at 2 13 09 AM" src="https://github.com/user-attachments/assets/6ce51ba5-fb4b-4a73-90a5-fa192431b300">

***

### Q. 테스트가 실패했을 때, 어떤 Case가 실패했는지 확인하는 방법은?
1. Actions 페이지에서 실패한 Workflow를 클릭합니다.
2. 실패한 Job을 클릭합니다. (아래 사진 참고)
    <img width="1458" alt="Screenshot 2024-12-01 at 2 17 53 AM" src="https://github.com/user-attachments/assets/f737d924-9891-4e35-beb7-1c75f91d52a3">
3. `game-ci/unity-test-runner@v4`라는 이름을 가진 Step의 로그들이 펼쳐질 것입니다. 이 때, 웹브라우저 상에서 `<stack-trace>`를 검색하세요.
4. 검색된 위치 부근에 stack trace (어디 Test Case가 실패했는지)와 함께 failure message를 확인할 수 있습니다.
