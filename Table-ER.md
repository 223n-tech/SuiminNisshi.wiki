```puml
@startuml
title 修正後のテーブル構造（ER図）

' 利用者情報
entity "users" {
  +id [PK]
  ==
  user_id:varchar(50) [UK]
  user_name:varchar(50)
  email:varchar(255)
  password:varchar(255)
  role:enum('user','medical')
  created:datetime
  modified:datetime
  deleted:datetime
  --
  indexes:
  - idx_user_id
}

' 睡眠状態マスタ
entity "sleep_statuses" {
  +id [PK]
  ==
  status_name:varchar(100)
  status_code:varchar(20)
  status_description:text
  display_order:int
  is_active:boolean
  created:datetime
  modified:datetime
}

' 睡眠記録
entity "sleep_diaries" {
  +id [PK]
  ==
  #user_id [FK(users,id)]
  diary_date:date
  memo:text
  created:datetime
  modified:datetime
  deleted:datetime
  --
  indexes:
  - idx_user_diary_date
}

' 睡眠時間別状態
entity "sleep_time_entries" {
  +id [PK]
  ==
  #sleep_diary_id [FK(sleep_diaries,id)]
  #status_id [FK(sleep_statuses,id)]
  time_slot:time
  created:datetime
  modified:datetime
  --
  indexes:
  - idx_diary_time
}

' 睡眠記録コメント
entity "sleep_comments" {
  +id [PK]
  ==
  #sleep_diary_id [FK(sleep_diaries,id)]
  comment_time:datetime
  comment:text
  created:datetime
  modified:datetime
  deleted:datetime
  --
  indexes:
  - idx_diary_comment_time
}

' PDF出力履歴
entity "pdf_exports" {
  +id [PK]
  ==
  #sleep_diary_id [FK(sleep_diaries,id)]
  exported_by:int [FK(users,id)]
  file_path:varchar(255)
  exported_at:datetime
  created:datetime
}

' アクティビティログ
entity "activity_logs" {
  +id [PK]
  ==
  #user_id [FK(users,id)]
  action:varchar(50)
  target_table:varchar(50)
  target_id:int
  details:text
  ip_address:varchar(45)
  created:datetime
}

' リレーション
users ||--o{ sleep_diaries
users ||--o{ activity_logs
users ||--o{ pdf_exports
sleep_diaries ||--o{ sleep_time_entries
sleep_diaries ||--o{ sleep_comments
sleep_diaries ||--o{ pdf_exports
sleep_statuses ||--o{ sleep_time_entries

@enduml
```