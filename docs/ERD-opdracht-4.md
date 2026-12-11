# ERD opdracht 4 — schema zoals in de code

Dit ERD beschrijft de fysieke MySQL-database `jamin_opdracht2` zoals die uit de projectcode volgt. Het is vergeleken met `db/createscript.sql`, de Laravel-migraties in `database/migrations/`, de SQL-aanroepen in `app/Models/Product.php` en `app/Models/Leverancier.php`, en de bestaande tabellen in MySQL.

De zeven hoofdtabellen komen uit het createscript. De overige tabellen komen uit de Laravel-migraties. Daardoor bevat het ERD ook de Laravel-systeemtabellen die werkelijk in dezelfde database staan. Voor de exacte SQL-typen, defaults, nullability en indexnamen is ook [`ERD-opdracht-4.dbml`](ERD-opdracht-4.dbml) opgenomen.

```mermaid
erDiagram
    Product {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        varchar_100 Naam "varchar(100) NOT NULL"
        char_13 Barcode UK "char(13) NOT NULL; UQ_Product_Barcode"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }
    Allergeen {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        varchar_100 Naam "varchar(100) NOT NULL"
        varchar_250 Omschrijving "varchar(250) NOT NULL"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }
    Contact {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        varchar_100 Straatnaam "varchar(100) NOT NULL"
        varchar_10 Huisnummer "varchar(10) NOT NULL"
        varchar_7 Postcode "varchar(7) NOT NULL"
        varchar_100 Stad "varchar(100) NOT NULL"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }
    Leverancier {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        varchar_100 Naam "varchar(100) NOT NULL"
        varchar_100 ContactPersoon "varchar(100) NOT NULL"
        varchar_20 LeverancierNummer UK "varchar(20) NOT NULL; UQ_Leverancier_Nummer"
        varchar_20 Mobiel "varchar(20) NOT NULL"
        int_unsigned ContactId FK "int unsigned NULL; FK_Leverancier_Contact"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }
    Magazijn {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        int_unsigned ProductId FK "int unsigned NOT NULL UNIQUE; FK_Magazijn_Product; UQ_Magazijn_Product"
        decimal_6_2_unsigned VerpakkingsEenheid "decimal(6,2) unsigned NOT NULL"
        int_unsigned AantalAanwezig "int unsigned NULL"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }
    ProductPerAllergeen {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        int_unsigned ProductId FK "int unsigned NOT NULL; FK_ProductPerAllergeen_Product"
        int_unsigned AllergeenId FK "int unsigned NOT NULL; FK_ProductPerAllergeen_Allergeen"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }
    ProductPerLeverancier {
        int_unsigned Id PK "int unsigned NOT NULL AUTO_INCREMENT"
        int_unsigned LeverancierId FK "int unsigned NOT NULL; FK_ProductPerLeverancier_Leverancier"
        int_unsigned ProductId FK "int unsigned NOT NULL; FK_ProductPerLeverancier_Product"
        date DatumLevering "date NOT NULL"
        int_unsigned Aantal "int unsigned NOT NULL"
        date DatumEerstVolgendeLevering "date NULL"
        bit_1 IsActief "bit(1) NOT NULL DEFAULT b'1'"
        varchar_250 Opmerking "varchar(250) NULL"
        datetime_6 DatumAangemaakt "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)"
        datetime_6 DatumGewijzigd "datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
    }

    users {
        bigint_unsigned id PK "bigint unsigned NOT NULL AUTO_INCREMENT"
        varchar_255 name "varchar(255) NOT NULL"
        varchar_255 email UK "varchar(255) NOT NULL; users_email_unique"
        varchar_255 rolename "varchar(255) NOT NULL DEFAULT medewerker"
        timestamp email_verified_at "timestamp NULL"
        varchar_255 password "varchar(255) NOT NULL"
        varchar_100 remember_token "varchar(100) NULL"
        timestamp created_at "timestamp NULL"
        timestamp updated_at "timestamp NULL"
    }
    password_reset_tokens {
        varchar_255 email PK "varchar(255) NOT NULL"
        varchar_255 token "varchar(255) NOT NULL"
        timestamp created_at "timestamp NULL"
    }
    sessions {
        varchar_255 id PK "varchar(255) NOT NULL"
        bigint_unsigned user_id "bigint unsigned NULL; INDEX sessions_user_id_index; no foreign key in migration"
        varchar_45 ip_address "varchar(45) NULL"
        text user_agent "text NULL"
        longtext payload "longtext NOT NULL"
        int last_activity "int NOT NULL; INDEX sessions_last_activity_index"
    }
    cache {
        varchar_255 key PK "varchar(255) NOT NULL"
        mediumtext value "mediumtext NOT NULL"
        int expiration "int NOT NULL"
    }
    cache_locks {
        varchar_255 key PK "varchar(255) NOT NULL"
        varchar_255 owner "varchar(255) NOT NULL"
        int expiration "int NOT NULL"
    }
    jobs {
        bigint_unsigned id PK "bigint unsigned NOT NULL AUTO_INCREMENT"
        varchar_255 queue "varchar(255) NOT NULL; INDEX jobs_queue_index"
        longtext payload "longtext NOT NULL"
        tinyint_unsigned attempts "tinyint unsigned NOT NULL"
        int_unsigned reserved_at "int unsigned NULL"
        int_unsigned available_at "int unsigned NOT NULL"
        int_unsigned created_at "int unsigned NOT NULL"
    }
    job_batches {
        varchar_255 id PK "varchar(255) NOT NULL"
        varchar_255 name "varchar(255) NOT NULL"
        int total_jobs "int NOT NULL"
        int pending_jobs "int NOT NULL"
        int failed_jobs "int NOT NULL"
        longtext failed_job_ids "longtext NOT NULL"
        mediumtext options "mediumtext NULL"
        int cancelled_at "int NULL"
        int created_at "int NOT NULL"
        int finished_at "int NULL"
    }
    failed_jobs {
        bigint_unsigned id PK "bigint unsigned NOT NULL AUTO_INCREMENT"
        varchar_255 uuid UK "varchar(255) NOT NULL; failed_jobs_uuid_unique"
        text connection "text NOT NULL"
        text queue "text NOT NULL"
        longtext payload "longtext NOT NULL"
        longtext exception "longtext NOT NULL"
        timestamp failed_at "timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP"
    }
    migrations {
        int_unsigned id PK "int unsigned NOT NULL AUTO_INCREMENT"
        varchar_255 migration "varchar(255) NOT NULL"
        int batch "int NOT NULL"
    }

    Contact o|--o{ Leverancier : "ContactId is nullable; FK is niet unique"
    Product ||--o| Magazijn : "ProductId is unique"
    Product ||--o{ ProductPerAllergeen : "ProductId FK"
    Allergeen ||--o{ ProductPerAllergeen : "AllergeenId FK"
    Product ||--o{ ProductPerLeverancier : "ProductId FK"
    Leverancier ||--o{ ProductPerLeverancier : "LeverancierId FK"
```

## Code-naar-ERD-controle

| Onderdeel | Codebron | Wat overeenkomt |
|---|---|---|
| Zeven magazijntabellen | `db/createscript.sql` | Alle kolommen, typen, nullable velden, defaults, primaire en unieke sleutels en foreign keys. |
| Laravel-tabellen | `database/migrations/0001_01_01_000000_create_users_table.php`, `..._000001_create_cache_table.php`, `..._000002_create_jobs_table.php` | De tabellen `users`, `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs` en `migrations`. |
| Gebruikersrol | `database/migrations/2026_09_10_130000_add_role_to_users_table.php` en `2026_09_10_140000_rename_role_to_rolename.php` | `users.rolename`, `varchar(255) NOT NULL DEFAULT 'medewerker'`. |
| Query's en relaties | `app/Models/Product.php`, `app/Models/Leverancier.php` | Alle gebruikte tabel- en kolomnamen; de zes getekende relaties bestaan ook als foreign keys in MySQL. |

De koppelingsregel `UQ_ProductPerAllergeen (ProductId, AllergeenId)` staat als samengestelde unieke index in de DBML-bron. Laravel `sessions.user_id` is alleen geïndexeerd: de migratie maakt daar geen foreign key van, dus het ERD verzint er geen.
