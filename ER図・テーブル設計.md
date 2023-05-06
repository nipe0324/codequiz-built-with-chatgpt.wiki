## ER図

```mermaid
erDiagram
  users ||--o{ user_answers : has
  users ||--o{ user_challenges : has
  users ||--o{ rankings : has
  users ||--o{ questions : creates
  categories ||--o{ questions : categorized_in
  categories ||--o{ rankings : categorized_in
  categories ||--o{ user_challenges : categorized_in
  difficulties ||--o{ questions : has
  difficulties ||--o{ rankings : has
  difficulties ||--o{ user_challenges : has
  questions ||--o{ question_choices : has
  question_choices ||--o{ user_answers : selected
  user_challenges ||--o{ user_answers : has

  users {
    id bigint
    username varchar(255)
    email varchar(255)
    password varchar(255)
    created_at timestamp
  }

  categories {
    id bigint
    name varchar(255)
    created_at timestamp
    updated_at timestamp
  }

  difficulties {
    id bigint
    name varchar(255)
    created_at timestamp
    updated_at timestamp
  }

  questions {
    id bigint
    category_id bigint
    difficulty_id bigint
    question text
    explanation text
    creator_id bigint
    created_at timestamp
    updated_at timestamp
  }

  question_choices {
    id bigint
    question_id bigint
    explanation text
    is_correct boolean
    created_at timestamp
    updated_at timestamp
  }

  user_challenges {
    id bigint
    user_id bigint
    category_id bigint
    difficulty_id bigint
    total_questions int
    correct_questions int
    current_questions int
    created_at timestamp
    updated_at timestamp
  }

  user_answers {
    id bigint
    user_id bigint
    user_challenge_id bigint
    question_choice_id bigint
    answered_at timestamp
    created_at timestamp
    updated_at timestamp
  }

  rankings {
    id bigint
    category_id bigint
    difficulty_id bigint
    user_id bigint
    score int
    created_at timestamp
    updated_at timestamp
  }
```

## 参考： ChatGPT

機能一覧 to テーブル定義

<img width="614" alt="スクリーンショット 2023-05-05 17 51 34" src="https://user-images.githubusercontent.com/2967009/236415598-cdf3e791-b55d-4143-86d6-a9d1be4d912c.png">

テーブル定義 to marmeidのER図

<img width="687" alt="スクリーンショット 2023-05-05 18 18 54" src="https://user-images.githubusercontent.com/2967009/236420956-d4899567-5488-4492-b0be-783cc5c064ea.png">
