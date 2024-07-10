```puml
@startuml
title テーブル構造（ER図）

' ユーザ情報
entity "User"{
  +ID [PK]
  ==
  #User_id:varchar(50)
  User_name:nvarchar(50)
  CreatedDate:datetime
  UpdatedDate:datetime
  DeletedDate:datetime
}

' 睡眠状態
entity "Sleep_status"{
  +ID [PK]
  ==
  Status_name:nvarchar(100)
  Status_comments:nvarchar(100)
}

' 睡眠記録
entity "Sleep_nisshi"{
  +ID [PK]
  ==
  #User_id [FK(User,ID)]
  #Nisshi_date:date
  Status_1200 [FK(Sleep_status,ID)]
  Status_1230 [FK(Sleep_status,ID)]
  Status_1300 [FK(Sleep_status,ID)]
  Status_1330 [FK(Sleep_status,ID)]
  Status_1400 [FK(Sleep_status,ID)]
  Status_1430 [FK(Sleep_status,ID)]
  Status_1500 [FK(Sleep_status,ID)]
  Status_1530 [FK(Sleep_status,ID)]
  Status_1600 [FK(Sleep_status,ID)]
  Status_1630 [FK(Sleep_status,ID)]
  Status_1700 [FK(Sleep_status,ID)]
  Status_1730 [FK(Sleep_status,ID)]
  Status_1800 [FK(Sleep_status,ID)]
  Status_1830 [FK(Sleep_status,ID)]
  Status_1900 [FK(Sleep_status,ID)]
  Status_1930 [FK(Sleep_status,ID)]
  Status_2000 [FK(Sleep_status,ID)]
  Status_2030 [FK(Sleep_status,ID)]
  Status_2100 [FK(Sleep_status,ID)]
  Status_2130 [FK(Sleep_status,ID)]
  Status_2200 [FK(Sleep_status,ID)]
  Status_2230 [FK(Sleep_status,ID)]
  Status_2300 [FK(Sleep_status,ID)]
  Status_2330 [FK(Sleep_status,ID)]
  Status_2400 [FK(Sleep_status,ID)]
  Status_2430 [FK(Sleep_status,ID)]
  Status_0100 [FK(Sleep_status,ID)]
  Status_0130 [FK(Sleep_status,ID)]
  Status_0200 [FK(Sleep_status,ID)]
  Status_0230 [FK(Sleep_status,ID)]
  Status_0300 [FK(Sleep_status,ID)]
  Status_0330 [FK(Sleep_status,ID)]
  Status_0400 [FK(Sleep_status,ID)]
  Status_0430 [FK(Sleep_status,ID)]
  Status_0500 [FK(Sleep_status,ID)]
  Status_0530 [FK(Sleep_status,ID)]
  Status_0600 [FK(Sleep_status,ID)]
  Status_0630 [FK(Sleep_status,ID)]
  Status_0700 [FK(Sleep_status,ID)]
  Status_0730 [FK(Sleep_status,ID)]
  Status_0800 [FK(Sleep_status,ID)]
  Status_0830 [FK(Sleep_status,ID)]
  Status_0900 [FK(Sleep_status,ID)]
  Status_0930 [FK(Sleep_status,ID)]
  Status_1000 [FK(Sleep_status,ID)]
  Status_1030 [FK(Sleep_status,ID)]
  Status_1100 [FK(Sleep_status,ID)]
  Status_1130 [FK(Sleep_status,ID)]
  CreatedDate:datetime
  UpdatedDate:datetime
  DeletedDate:datetime
}

' 睡眠記録
entity "Sleep_comments"{
  +ID [PK]
  ==
  #Sleep_nisshi_id [FK(Sleep_nisshi,ID)]
  Comment_time:datetime
  Comments:nvarchar(100)
  CreatedDate:datetime
  UpdatedDate:datetime
  DeletedDate:datetime
}

' リレーション
User ||--o{ Sleep_nisshi
Sleep_status ||--o{ Sleep_nisshi
Sleep_nisshi ||--o{ Sleep_comments
@enduml
```