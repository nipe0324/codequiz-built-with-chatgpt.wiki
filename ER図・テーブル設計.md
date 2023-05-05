## ER図

```mermaid
erDiagram
  users ||--o{ user_answers : has
  users ||--o{ user_challenges : has
  users ||--o{ rankings : has
  users ||--o{ quizzes : creates
  categories ||--o{ quizzes : categorized_in
  categories ||--o{ rankings : categorized_in
  difficulty_levels ||--o{ quizzes : has
  difficulty_levels ||--o{ rankings : has
  quizzes ||--o{ quiz_choices : has
  quiz_choices ||--o{ user_answers : selected
  user_challenges ||--o{ user_answers : has

  users {
    id int
    username varchar
    email varchar
    password varchar
    created_at timestamp
  }

  categories {
    id int
    name varchar
  }

  difficulty_levels {
    id int
    name varchar
  }

  quizzes {
    id int
    category_id int
    difficulty_level_id int
    question text
    explanation text
    creator_id int
  }

  quiz_choices {
    id int
    quiz_id int
    explanation text
    is_correct boolean
  }

  user_challenges {
    id int
    user_id int
    total_quizzes int
    correct_quizzes int
  }

  user_answers {
    id int
    user_id int
    user_challenge_id int
    quiz_choice_id int
    answered_at timestamp
  }

  rankings {
    id int
    category_id int
    difficulty_level_id int
    user_id int
    score int
  }
```

## 参考： ChatGPT

機能一覧 to テーブル定義

<img width="614" alt="スクリーンショット 2023-05-05 17 51 34" src="https://user-images.githubusercontent.com/2967009/236415598-cdf3e791-b55d-4143-86d6-a9d1be4d912c.png">

テーブル定義 to marmeidのER図

<img width="687" alt="スクリーンショット 2023-05-05 18 18 54" src="https://user-images.githubusercontent.com/2967009/236420956-d4899567-5488-4492-b0be-783cc5c064ea.png">
