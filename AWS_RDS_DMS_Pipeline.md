# AWS Data Migration Pipeline — RDS + DMS Setup



\---

## Architecture Overview

```
┌─────────────────┐         ┌─────────────────────────┐         ┌─────────────────┐
│  Source DB      │ ──────▶ │      AWS DMS            │ ──────▶ │  RDS MySQL      │
│  (MySQL/Other)  │         │  Replication Instance   │         │  (Target)       │
└─────────────────┘         └───────────┬─────────────┘         └─────────────────┘
                                        │
                            ┌───────────┴───────────┐
                            │                       │
                       Full Load              CDC / Incremental
                    (Existing Data)          (Ongoing Changes)
```


## Day 1 — RDS Setup aur MySQL Connection

### Step 1: RDS Instance Create Karna

**AWS Console → RDS → Create Database**

|Setting|Value|
|-|-|
|Engine|MySQL|
|Instance Class|`db.t3.micro` / `db.t3.small`|
|Storage|As per requirement allocate kiya|
|Master Username|Custom username set kiya|
|Master Password|Strong password set kiya|

**Connectivity Configuration:**

* VPC select kiya
* Public access: Enable/Disable (requirement ke hisaab se)
* Security Group configure kiya

\---

### Step 2: Security Group Configuration

|Rule Type|Protocol|Port|Source|
|-|-|-|-|
|Inbound|TCP|3306|Apna IP / Source DB range|
|Outbound|All|All|0.0.0.0/0|

>  \*\*Important:\*\* Port 3306 inbound allow karna zaroori hai — warna connection refuse hoga.

\---

### Step 3: MySQL Client se RDS Connect Karna

```bash
mysql -h <rds-endpoint> -P 3306 -u <username> -p
```

* Endpoint: RDS Console ke **Connectivity \& Security** tab se copy kiya
* Successfully connect hone ke baad database aur tables create kiye

**Example — Database aur Table setup:**

```sql
CREATE DATABASE target\_db;
USE target\_db;

-- Tables source ke structure ke hisaab se create kiye
```

\---

## Day 2 — DMS Setup for Data Migration

### Step 1: Replication Instance Create Karna

**AWS DMS Console → Replication Instances → Create**

|Setting|Value|
|-|-|
|Instance Class|Requirement ke hisaab se select|
|VPC|Same VPC jo RDS ke liye use ki|
|Subnet Group|Configure kiya|
|Multi-AZ|As per requirement|

\---

### Step 2: Source Endpoint Banana

**Endpoint type:** Source

|Field|Value|
|-|-|
|Endpoint Identifier|`source-endpoint`|
|Source Engine|MySQL (ya jo bhi source tha)|
|Server Name|Source DB host/IP|
|Port|3306|
|Username|Source DB username|
|Password|Source DB password|

**Test connection successful**

\---

### Step 3: Target Endpoint Banana

**Endpoint type:** Target

|Field|Value|
|-|-|
|Endpoint Identifier|`target-rds-endpoint`|
|Target Engine|MySQL (RDS)|
|Server Name|RDS Endpoint|
|Port|3306|
|Username|RDS Master Username|
|Password|RDS Master Password|

**Test connection successful**

>  \*\*Tip:\*\* Task create karne se \*\*pehle\*\* dono endpoints ka connection test karna zaroori hai. Agar test fail ho toh task kabhi kaam nahi karega.

\---

## Migration Tasks

### Task 1: Full Load

> \*\*Goal:\*\* Source database ka poora existing data ek baar target RDS mein copy karna.

**Migration type:** `Migrate existing data`

**Settings:**

|Setting|Value|
|-|-|
|Target table preparation mode|Drop tables on target|
|LOB settings|Configure as per data type|
|Schema / Table mapping|Required tables select kiye|

**Table Mapping (JSON):**

```json
{
  "rules": \[
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "full-load-rule",
      "object-locator": {
        "schema-name": "<source-schema>",
        "table-name": "%"
      },
      "rule-action": "include"
    }
  ]
}
```

**Result:** Task successfully run hua → Source se target par saara data migrate ho gaya

\---

### Task 2: Incremental Load (CDC — Change Data Capture)

> \*\*Goal:\*\* Full Load ke baad jo bhi naye inserts, updates, deletes ho — unhe real-time target mein sync karna.

**Migration type:** `Replicate data changes only`  
*(ya `Migrate existing data + replicate ongoing changes` agar dono ek saath chahiye)*

#### CDC ke liye Binary Logging Enable Karna (Source MySQL)

RDS Parameter Group mein yeh values set karo:

|Parameter|Value|
|-|-|
|`binlog\_format`|ROW|
|`binlog\_checksum`|NONE|
|`log\_bin`|ON|

> RDS Console → \*\*Parameter Groups\*\* → Edit → Save → RDS instance reboot

**Replication privilege source user ko dena:**

```sql
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON \*.\* TO '<username>'@'%';
FLUSH PRIVILEGES;
```

**CDC Task Settings:**

|Setting|Value|
|-|-|
|Migration type|Replicate data changes only|
|CDC start point|From beginning / Custom timestamp|
|Replication instance|Same instance jo pehle create ki|
|Source endpoint|Source endpoint|
|Target endpoint|Target RDS endpoint|

**Result:** Ongoing replication shuru → Real-time data sync chal raha hai

\---

## Verification — Kaam Sahi Hua ya Nahi Check Karna

Source mein data insert/update karo:

```sql
-- Source mein naya data daalo
INSERT INTO <table\_name> (col1, col2) VALUES ('value1', 'value2');
UPDATE <table\_name> SET col1 = 'updated' WHERE id = 1;
```

Target RDS mein check karo:

```sql
-- Target mein same data dikhna chahiye
SELECT \* FROM <table\_name>;
```

\---

## Key Learnings

1. **Security Groups** dhyan se configure karo — port 3306 open hona zaroori hai, warna connection hi nahi banega.
2. **Endpoints test karo** task create karne se pehle — ek baar test fail ho toh task start hi nahi hoga.
3. **CDC ke liye binary logging** source database mein pehle se enabled hona chahiye.
4. **Sahi order follow karo:** Full Load pehle complete karo, phir CDC task shuru karo.
5. **Same VPC** use karo RDS aur DMS dono ke liye — cross-VPC connectivity issues create karta hai.

\---



\---

