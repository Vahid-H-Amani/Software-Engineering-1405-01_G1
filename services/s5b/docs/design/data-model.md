# Main Decisions

- **Special PostgreSQL extensions (e.g., PostGIS):** No; S5 does not require PostGIS or spatial extensions because it does not store authoritative geometries, strips photo time/location metadata before public release, and references external entities only via foreign-key-free IDs.
- **Handling other services' data:** Uses a hybrid **owned snapshot/cache + foreign-key-free ID reference** approach; computed place ratings (`s5b_place_rating_snapshot`) and organizer trust scores (`s5b_organizer_trust_snapshot`) are retained as snapshots with computation versions and timestamps for low-latency reads by consumers (such as S1, S2, and S3) without recomputing on every request, while external IDs (`user_id`, `place_id`, `heritage_id`, `organizer_id`) have no foreign keys and any temporary fallback data during peer outages remains non-authoritative cache/contract state.
- **Backups:** Automated periodic backups are taken on S5's isolated PostgreSQL database (per the Stage 1 decision), paired with durable object storage for original and derived media and full recomputability of snapshots from accepted records[cite: 4, 5, 10, 41].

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

## `s5b_review_voucher`
Stores single-use, signed proof-of-attendance vouchers; a `UNIQUE` constraint on `voucher_hash` prevents concurrent acceptance of duplicate vouchers at the DB level.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique voucher identifier |
| `voucher_hash` | `VARCHAR` | NOT NULL, UNIQUE | Hash or unique identifier of the voucher to prevent reuse |
| `issuer_service` | `VARCHAR` | NOT NULL | Service that issued the voucher (`S2`, `S3`, `S4`) |
| `target_type` | `VARCHAR` | NOT NULL | Attendance target type (`place`, `trail`, `experience`) |
| `target_id` | `BIGINT` | NOT NULL | Target identifier without a foreign key |
| `user_id` | `BIGINT` | NOT NULL | User identifier in the core system without a foreign key |
| `status` | `VARCHAR` | NOT NULL | Voucher status (`issued`, `used`, `expired`, `revoked`) |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Voucher expiration timestamp |
| `used_at` | `TIMESTAMPTZ` | NULL | Timestamp when the voucher was redeemed |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp when the voucher was issued or recorded |

## `s5b_review`
Core review record supporting in-place edits (`updated_at`) with statuses `accepted`, `waiting-for-human-review`, `auto-rejected`, and `human-rejected`; optional (`0..1`) link to a voucher to match the voucher model.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique review identifier |
| `voucher_id` | `BIGINT` | FK, UNIQUE, NULL | Reference to the redeemed voucher in `s5b_review_voucher` |
| `user_id` | `BIGINT` | NOT NULL | Review author identifier without a foreign key |
| `target_type` | `VARCHAR` | NOT NULL | Review target type |
| `target_id` | `BIGINT` | NOT NULL | Target identifier without a foreign key |
| `rating` | `SMALLINT` | NOT NULL | Numeric rating submitted by the user |
| `body` | `TEXT` | NOT NULL | Review text |
| `status` | `VARCHAR` | NOT NULL | Moderation status (`accepted`, `waiting-for-human-review`, `auto-rejected`, `human-rejected`) |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Initial creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp of the last in-place edit or status change |

## `s5b_media`
Parent media record (photo, audio, panorama) tracking EXIF stripping and duplicate-detection hashes; can be attached to a review or stored independently (e.g., for S4/S7/S8).

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique media identifier |
| `review_id` | `BIGINT` | FK, NULL | Optional reference to `s5b_review` when attached to a review |
| `uploader_user_id` | `BIGINT` | NOT NULL | Uploading user identifier without a foreign key |
| `owner_service` | `VARCHAR` | NOT NULL | Requesting service or content owner (`s5b`, `S4`, `S7`, `S8`) |
| `target_type` | `VARCHAR` | NOT NULL | Media target type |
| `target_id` | `BIGINT` | NOT NULL | Target identifier without a foreign key |
| `media_kind` | `VARCHAR` | NOT NULL | Media type (`photo`, `audio`, `panorama`) |
| `storage_key` | `VARCHAR` | NOT NULL | Key or path of the original file in object storage |
| `mime_type` | `VARCHAR` | NOT NULL | File MIME type |
| `content_hash` | `VARCHAR` | NOT NULL | Content hash of the file |
| `perceptual_hash` | `VARCHAR` | NULL | Perceptual hash for duplicate image detection |
| `status` | `VARCHAR` | NOT NULL | Media processing and publication status |
| `exif_stripped` | `BOOLEAN` | NOT NULL | Indicates whether time/location metadata was stripped prior to publication |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Media creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL | Last update timestamp |

## `s5b_media_variant`
Derived variants of each media item with processing status, retry counter, and last error so the parent table stays lean.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique variant identifier |
| `media_id` | `BIGINT` | FK, NOT NULL | Reference to parent media in `s5b_media` |
| `variant_kind` | `VARCHAR` | NOT NULL | Variant type (`thumbnail`, `public_no_exif`, `audio_mp3`, `tiles`) |
| `storage_key` | `VARCHAR` | NOT NULL | Path of the derived variant in object storage |
| `status` | `VARCHAR` | NOT NULL | Variant processing status |
| `retry_count` | `INT` | NOT NULL | Background queue retry count |
| `last_error` | `TEXT` | NULL | Last error recorded during processing or in the dead-letter queue |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Record creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp of the last status change |

## `s5b_place_feature`
Records and verifies place features (e.g., wheelchair access) separately from reviews; logical uniqueness on `(place_id, reporter_user_id, feature_key)` prevents inflating feature weight with multiple reviews.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique feature record identifier |
| `place_id` | `BIGINT` | NOT NULL | Place identifier without a foreign key |
| `reporter_user_id` | `BIGINT` | NOT NULL | Reporting user identifier without a foreign key |
| `feature_key` | `VARCHAR` | NOT NULL | Feature key (e.g., `wheelchair_access`) |
| `feature_value` | `VARCHAR` | NOT NULL | Recorded value for the feature |
| `status` | `VARCHAR` | NOT NULL | Feature verification status (`pending`, `verified`, `rejected`) |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL | Last update timestamp |

## `s5b_damage_report`
Standalone damage reports for heritage sites (for forwarding to S7) with review status and forwarding timestamp.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique damage report identifier |
| `heritage_id` | `BIGINT` | NOT NULL | Heritage site identifier in S7 without a foreign key |
| `reporter_user_id` | `BIGINT` | NOT NULL | Reporter identifier without a foreign key |
| `severity` | `VARCHAR` | NOT NULL | Damage severity (`minor`, `moderate`, `severe`) |
| `description` | `TEXT` | NOT NULL | Damage description |
| `status` | `VARCHAR` | NOT NULL | Review and forwarding status |
| `forwarded_at` | `TIMESTAMPTZ` | NULL | Timestamp when the verified report was forwarded to S7 |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Report creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL | Last update timestamp |

## `s5b_moderation_action`
Lightweight audit log of moderation/status-change decisions for reviews, media, or damage reports, recording the decision source (`rule`, `classifier`, `human`).

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT` | PK | Unique moderation action identifier |
| `entity_type` | `VARCHAR` | NOT NULL | Entity type (`review`, `media`, `damage_report`) |
| `entity_id` | `BIGINT` | NOT NULL | In-service entity identifier without a foreign key |
| `moderator_user_id` | `BIGINT` | NULL | Human moderator identifier for manual reviews |
| `action_source` | `VARCHAR` | NOT NULL | Decision source (`rule`, `classifier`, `human`) |
| `from_status` | `VARCHAR` | NOT NULL | Status prior to the change |
| `to_status` | `VARCHAR` | NOT NULL | Status after the change |
| `reason` | `TEXT` | NULL | Explanation or reason for the decision |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Decision timestamp |

## `s5b_place_rating_snapshot`
Cache/snapshot of Bayesian average and accepted review count per place for fast responses to consuming services.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `place_id` | `BIGINT` | PK | Place identifier without a foreign key |
| `bayesian_score` | `NUMERIC` | NOT NULL | Computed Bayesian average |
| `accepted_count` | `INT` | NOT NULL | Count of accepted reviews |
| `calculation_version` | `BIGINT` | NOT NULL | Snapshot computation version |
| `computed_at` | `TIMESTAMPTZ` | NOT NULL | Last computation timestamp |

## `s5b_organizer_trust_snapshot`
Cache/snapshot of organizer trust score for S3 along with computation version.

| Column | Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `organizer_id` | `BIGINT` | PK | Organizer identifier without a foreign key |
| `trust_score` | `NUMERIC` | NOT NULL | Computed trust score |
| `verified_events_count` | `INT` | NOT NULL | Count of verified events or experiences |
| `calculation_version` | `BIGINT` | NOT NULL | Snapshot computation version |
| `computed_at` | `TIMESTAMPTZ` | NOT NULL | Last computation timestamp |

# Contract & Data
