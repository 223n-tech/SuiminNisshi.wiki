```puml
@startuml
title: ユースケース図
skinparam actorStyle awesome
left to right direction

' アクター定義
actor :利用者: as User
actor :医療関係者: as Medical
actor :システム管理者: as Admin

' システム境界
rectangle 睡眠日誌アプリケーション {
  ' 認証・認可
  package 認証管理 {
    usecase (ログインする) as Login
    usecase (ログアウトする) as Logout
    usecase (パスワードを変更する) as ChangePassword
  }

  ' 日誌管理
  package 日誌管理 {
    usecase (日誌を作成する) as CreateDiary
    usecase (日誌を編集する) as EditDiary
    usecase (日誌を閲覧する) as ViewDiary
    usecase (日誌を検索する) as SearchDiary
    usecase (コメントを追加する) as AddComment
  }

  ' データ出力
  package データ出力 {
    usecase (PDFを出力する) as ExportPDF
    usecase (CSVを出力する) as ExportCSV
    usecase (日誌を共有する) as ShareDiary
  }

  ' 分析・レポート
  package 分析・レポート {
    usecase (睡眠パターンを分析する) as AnalyzeSleep
    usecase (統計レポートを生成する) as GenerateReport
    usecase (傾向を確認する) as ViewTrends
  }

  ' システム管理
  package システム管理 {
    usecase (ユーザーを管理する) as ManageUsers
    usecase (マスタデータを管理する) as ManageMaster
    usecase (ログを確認する) as ViewLogs
    usecase (バックアップを取得する) as Backup
  }
}

' アクターとユースケースの関連
User --> Login
User --> Logout
User --> CreateDiary
User --> EditDiary
User --> ViewDiary
User --> AddComment
User --> ChangePassword
User --> ExportPDF

Medical --> Login
Medical --> ViewDiary
Medical --> SearchDiary
Medical --> AnalyzeSleep
Medical --> GenerateReport
Medical --> ViewTrends
Medical --> ExportPDF
Medical --> ExportCSV
Medical --> ShareDiary

Admin --> ManageUsers
Admin --> ManageMaster
Admin --> ViewLogs
Admin --> Backup

' 包含関係
CreateDiary ..> Login : <<include>>
EditDiary ..> Login : <<include>>
ViewDiary ..> Login : <<include>>
ManageUsers ..> Login : <<include>>
ExportPDF ..> Login : <<include>>
AnalyzeSleep ..> ViewDiary : <<include>>

' 拡張関係
ShareDiary .> ViewDiary : <<extend>>
AddComment .> ViewDiary : <<extend>>
GenerateReport .> AnalyzeSleep : <<extend>>

@enduml
```