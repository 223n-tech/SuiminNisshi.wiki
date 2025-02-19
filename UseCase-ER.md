## 図

![UseCase図](https://www.plantuml.com/plantuml/dsvg/VLNTJkD65BxtKypTjXUx3n2jq6xPjZT5MZNjte_YQMAjOqVsH40h9F28420L0L4Yca19IY7G5ae3HUM7FCmmSV8MEsFdvyJvkKdiSxvlpldEENFyngNOeTcqgL63cYI6E3lXx85x_tFlAdmGvORcVZIi37Pm6k44jPquNJG9mlF4jTD4CyaF554REKOoHP5kE2H13TlIj1U8UpNkNNAlAOyI5x_wJsTQS02AYVoPlrjlBw_647RHzovn-fx2lR_lTVPgpqslvvyZkf70PW_2lLkL8SjnTkHVLFrYhWTygwUD83A4Y1hpVobeAYzi9MNc_a7LhnorId-qpmigHLRYx3mKh7ZibBC6-ab3w0Lgd__ShZzmTYyVnDQbj6LmuYDEagud31-04Sgw985TWZxZx6_k_SEzOtaGNzddtkRdAhjlxAHXZKVAEid2vuV1TfP6qTk1gakLALldteuuNc-Lhm5jDYKralVOTUTjHvVq9IqG4geDqmKge3cgebUWdUV7IYjVX44SWYbvPs1dSGB5lwrtoZb0-L8tw3H2P-_Vziaf87mmoFmqGkkuub_N025Ei9D8ZQ5mhy5PLRM2vIMntNmK6qU0-5RNP-rqcbXqK2xEre9fQ8grEx5H1XMBUA95U__kAnaZz47v2ndReT8vZ9wDVvYCbiu9siNgLQko3hMdi1FsOo11v7Ejmw8SNSx-ukmW69ay43BM7vKJNfLWxfe1eY73XqnOGGkRYp-Ik4b89iA_kMhNyp226exTtuRdwMjY4GTJyYsHkYCpBxmdKTnMhDgTl7EH2VdE8PRkWhwDh0QWUDGPbTjRV_y5lpiX28ISmvOyIAqhDqey39PcipyUa-bpsAN46Ry7ngkKks0adkmS2vPhJJsmakhBrfvuAW7k5r9uDXDKPocwZ_bAVNJPyvKBkNaxoxzhIYDw-N8cN5hmLQsb_ZjS1NqZkEnzav8HCO5xrxT5rbVF3kwFrlqOWEI01SI1LhWRe1qEBdH49XAwmDW1CymGMC5D1bPuNRNWawMiSBYW5SmCCFV60fZ2Rgi-YyAgAFuPVaCrq27qwbMtPYY6Nhysh8IPrSdCZAOQDXsXuar7WFGdOlf5ceY07P4WqD08KCfiRLR5mqrNvg2cQ8H55gZiboGDHcuAQBZt2WYJ6iQ-aN_PjFa9)

## Code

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