<div class="hidden">

#kaoiri #ジャスティス

</div>

## ER Diagram

```mermaid
ERDiagram
  channels
  messages ||--o{ tenant_message_settings : "response_message_id"
  friends ||--o{ webhook_raw_logs : "friend_id"
  friends ||--o{ line_events : "friend_id"
  webhook_daily_counts
```

## Legend

|Kí hiệu|Ý nghĩa|
|:--:|:--|
|--\||one|
|--{|many|
|--\|\||one and only one|
|--o\||zero or one|
|--\|{|one or many|
|--o{|zero or many|
