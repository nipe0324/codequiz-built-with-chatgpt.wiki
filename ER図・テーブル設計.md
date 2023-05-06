## ER図

```mermaid
erDiagram
  users ||--o{ user_answers : has
  users ||--o{ user_challenges : has
  users ||--o{ rankings : has
  users ||--o{ quizzes : creates
  categories ||--o{ quizzes : categorized_in
  categories ||--o{ rankings : categorized_in
  difficulties ||--o{ quizzes : has
  difficulties ||--o{ rankings : has
  quizzes ||--o{ quiz_choices : has
  quiz_choices ||--o{ user_answers : selected
  user_challenges ||--o{ user_answers : has

  users {
    id bitint
    username varchar(255)
    email varchar(255)
    password varchar(255)
    created_at timestamp
  }

  categories {
    id bitint
    name varchar(255)
    created_at timestamp
    updated_at timestamp
  }

  difficulties {
    id bitint
    name varchar(255)
  }

  quizzes {
    id bitint
    category_id bitint
    difficulty_id bitint
    question text
    explanation text
    creator_id bitint
  }

  quiz_choices {
    id bitint
    quiz_id bitint
    explanation text
    is_correct boolean
  }

  user_challenges {
    id bitint
    user_id bitint
    total_quizzes int
    correct_quizzes int
  }

  user_answers {
    id bitint
    user_id bitint
    user_challenge_id bitint
    quiz_choice_id bitint
    answered_at timestamp
  }

  rankings {
    id bitint
    category_id bitint
    difficulty_id bitint
    user_id bitint
    score int
  }
```

## 参考： ChatGPT

機能一覧 to テーブル定義

<img width="614" alt="スクリーンショット 2023-05-05 17 51 34" src="https://user-images.githubusercontent.com/2967009/236415598-cdf3e791-b55d-4143-86d6-a9d1be4d912c.png">

テーブル定義 to marmeidのER図

<img width="687" alt="スクリーンショット 2023-05-05 18 18 54" src="https://user-images.githubusercontent.com/2967009/236420956-d4899567-5488-4492-b0be-783cc5c064ea.png">

## 参考： ChatGPT

機能一覧 to テーブル定義

<img width="614" alt="スクリーンショット 2023-05-05 17 51 34" src="https://user-images.githubusercontent.com/2967009/236415598-cdf3e791-b55d-4143-86d6-a9d1be4d912c.png">

テーブル定義 to marmeidのER図

<img width="687" alt="スクリーンショット 2023-05-05 18 18 54" src="https://user-images.githubusercontent.com/2967009/236420956-d4899567-5488-4492-b0be-783cc5c064ea.png">
