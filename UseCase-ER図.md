```puml
@startuml
title: ユースケース図
skinparam actorStyle awesome
left to right direction

' 登場人物
rectangle Actor {
actor :利用者: as MU
actor :医療関係者: as MED
}

' ユースケース
rectangle APP {
usecase (アプリを起動する) as UC1_1


rectangle Menu {
usecase (メニューを開く) as UC_Main
}

rectangle Nisshi {
usecase (日誌を表示する) as UC2_1
usecase (日誌を編集する) as UC2_2
usecase (日誌を保存する) as UC2_3
usecase (日誌をPDF保存する) as UC2_4
usecase (日誌を医療関係者に渡す) as UC2_5
usecase (メニューに戻る) as UC3_1
}

rectangle Setting {
usecase (アプリを設定する) as UC4_1
usecase (メニューに戻る) as UC4_2
}

}

UC1_1 -down-|> UC_Main
UC_Main -down-|> UC2_1
UC_Main -down-|> UC4_1

UC2_1 -|> UC2_2
UC2_1 -|> UC3_1
UC2_1 -down-|> UC2_4

UC2_2 -down-|> UC2_3
UC2_2 -|> UC3_1

UC2_4 -|> UC2_5

UC3_1 -|> UC_Main

UC4_1 -|> UC4_2
UC4_2 -|> UC_Main

' 関係リンク
MU --> (UC1_1)
(UC2_5) --> MED
@enduml
```