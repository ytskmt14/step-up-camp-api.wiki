# 概要

## API一覧

## モデル一覧

|モデル名|概要|
|---|---|
|works|成果物管理|
|workTechIconList|成果物に紐づくアイコンリスト|
|contacts|お問い合わせ管理|

### works

|フィールド名|概要|type|constraint|
|---|---|---|---|
|title|成果物のタイトル|||
|description|成果物の説明|||
|img|成果物の画像|||
|thumbImg|成果物のサムネイル画像|||
|workTechIconId|使用技術のアイコン|||
|deliaverableUrl|成果物のURL|||
|githubUrl|githubのURL|||

### workTechIconLists

|フィールド名|概要|type|constraint|
|---|---|---|---|
|workTechIconId|worksと紐づけるためのid|||
|icon|iconの名称|||
|tooltip|tooltipの名称|||

### contacts

|フィールド名|概要|type|constraint|
|---|---|---|---|
|name|問合せ者の名前|||
|email|問合せ者のメールアドレス|||
|title|お問い合わせのタイトル|||
|content|お問い合わせの内容|||
