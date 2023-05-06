## URL一覧

- ホーム画面
    - GET /
- アカウント作成
    - GET /sign_up
    - POST /users
- ログイン・ログアウト
    - GET /sign_in
    - POST /session
    - DELETE /sign_out
- パスワードリセット
    - GET /passwords/new
    - POST /passwords
    - GET /users/:id/password/edit
    - PATCH /users/:id/password/edit
- カテゴリー・難易度選択画面
    - GET /quiz/challenges
    - POST /quiz/challenges
- クイズ画面
    - GET /quiz/challenges/:id/question
    - POST /quiz/challenges/:id/user_answers
- 回答結果画面
    - GET /quiz/challenges/:id/answer
- クイズ終了画面
    - GET /quiz/challenges/:id/result
- ランキング画面
    - GET /rankings
- マイページ
    - GET /mypage
- 学習履歴画面
    - GET /mypage/history
- 問題投稿画面
   - GET /mypage/quizzes
   - POST /mypage/quizzes
   - GET /mypage/quizzes/:id
   - PATCH /mypage/quizzes/:id 

## 参考: GPT

画面遷移図 to URL一覧

<img width="701" alt="スクリーンショット 2023-05-05 18 38 45" src="https://user-images.githubusercontent.com/2967009/236424999-e673033a-e92a-4255-b409-4b92caca19b9.png">

URLの単語はハイフンとアンダースコアどちらがよいですか？

<img width="662" alt="スクリーンショット 2023-05-05 19 35 46" src="https://user-images.githubusercontent.com/2967009/236436345-75450f17-ecca-4252-b4d4-4df2d47e3f41.png">

HTTPメソッドのpatchとputの違いを教えてください

<img width="654" alt="スクリーンショット 2023-05-05 19 35 52" src="https://user-images.githubusercontent.com/2967009/236436325-c67b06f8-ea91-4f0f-9a9f-da8f3c208a37.png">
