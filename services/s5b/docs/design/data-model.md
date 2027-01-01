# Main Decisions

# ER Diagram

```mermaid
erDiagram
    s5b_review_voucher {
        bigint id PK
        varchar voucher_hash UK
        varchar issuer_service
        varchar target_type
        bigint target_id
        bigint user_id
        varchar status
        timestamptz expires_at
        timestamptz used_at
        timestamptz created_at
    }

    s5b_review {
        bigint id PK
        bigint voucher_id FK
        bigint user_id
        varchar target_type
        bigint target_id
        smallint rating
        text body
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    s5b_media {
        bigint id PK
        bigint review_id FK
        bigint uploader_user_id
        varchar owner_service
        varchar target_type
        bigint target_id
        varchar media_kind
        varchar storage_key
        varchar mime_type
        varchar content_hash
        varchar perceptual_hash
        varchar status
        boolean exif_stripped
        timestamptz created_at
        timestamptz updated_at
    }

    s5b_media_variant {
        bigint id PK
        bigint media_id FK
        varchar variant_kind
        varchar storage_key
        varchar status
        int retry_count
        text last_error
        timestamptz created_at
        timestamptz updated_at
    }

    s5b_review_voucher ||--o| s5b_review : authorizes
    s5b_review ||--o{ s5b_media : attaches
    s5b_media ||--o{ s5b_media_variant : produces

```

```mermaid

erDiagram

    s5b_place_feature {
        bigint id PK
        bigint place_id
        bigint reporter_user_id
        varchar feature_key
        varchar feature_value
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

```

```mermaid
erDiagram

    s5b_damage_report {
        bigint id PK
        bigint heritage_id
        bigint reporter_user_id
        varchar severity
        text description
        varchar status
        timestamptz forwarded_at
        timestamptz created_at
        timestamptz updated_at
    }

```

```mermaid
erDiagram

    s5b_moderation_action {
        bigint id PK
        varchar entity_type
        bigint entity_id
        bigint moderator_user_id
        varchar action_source
        varchar from_status
        varchar to_status
        text reason
        timestamptz created_at
    }

  


```


```mermaid
erDiagram
  s5b_place_rating_snapshot {
        bigint place_id PK
        numeric bayesian_score
        int accepted_count
        bigint calculation_version
        timestamptz computed_at
    }
```

```mermaid
erDiagram
    s5b_organizer_trust_snapshot {
        bigint organizer_id PK
        numeric trust_score
        int verified_events_count
        bigint calculation_version
        timestamptz computed_at
    }
```


# Explanations of Tables

# Contract & Data
