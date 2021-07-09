# Users
## 概要

トレース対象となる、本サービスのユーザについての情報を登録する。

## スキーマ
Field | Type | Null | Key | Default | Extra
-- | -- | -- | -- | -- | --
id | bigint(20) unsigned | NO | PRI | null | auto_increment
name | text | YES |   | null |  
gender | char(1) | YES |   | null |  
birthday | date | YES |   | null |  

## 備考
### gender
* m: 男性
* f: 女性