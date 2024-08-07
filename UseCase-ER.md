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

  usecase (アプリを起動する) as AppStartup

  rectangle Menu {
    usecase (メニューを開く)   as Menu_1
    usecase (アプリを終了する) as Menu_2
    usecase (日誌を表示する)   as Menu_3
    usecase (設定を表示する)   as Menu_4
  }

  rectangle Nisshi {
    usecase (日誌を編集する)         as Nisshi_1
    usecase (日誌を保存する)         as Nisshi_2
    usecase (日誌をPDF保存する)      as ExportPDF
    usecase (メニューに戻る)         as Nisshi_4
  }

  rectangle PrintoutNisshi {
    usecase (日誌を医療関係者に渡す) as ToMED
  }

  rectangle Setting {
    usecase (アプリを設定する)       as Setting_1
    usecase (メニューに戻る)         as Setting_2
  }

}

' 関係リンク
AppStartup  --> Menu
Menu       <--> Nisshi
Menu       <--> Setting
MU          --> MED
MU          --> AppStartup
ExportPDF   --> ToMED
ToMED       --> MED
@enduml
```