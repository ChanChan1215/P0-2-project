# P0-2 WordPress Web / DB 分離

在 AWS Tokyo 區域建立公司官網練習環境：WordPress 網站放在 **public subnet 的 EC2**，MySQL 資料庫放在 **private subnet 的 RDS**。外網只能開網站，不能直接連資料庫。

本專案只做核心五個檢核點，**沒有使用會額外計費的 NAT Gateway 與 ALB**。

## 架構圖

```mermaid
flowchart LR
    Visitor[訪客瀏覽器] -->|HTTP 80| IGW[Internet Gateway]
    subgraph VPC["VPC wp-vpc 10.0.0.0/16"]
        subgraph Public["Public Subnet"]
            EC2["EC2 wp-web<br/>Amazon Linux 2023<br/>t3.micro<br/>Apache + PHP + WordPress"]
        end
        subgraph Private["Private Subnet"]
            RDS["RDS MySQL wp-db<br/>db.t3.micro / Single-AZ<br/>Public access: No"]
        end
        EC2 -->|"MySQL 3306<br/>只允許 web-sg"| RDS
    end
    IGW --> EC2
```

文字版：

```text
訪客瀏覽器
    │  HTTP 80
    ▼
Internet Gateway
    │
┌───┼────────────────── VPC：wp-vpc (10.0.0.0/16) ──────────────────┐
│   ▼                                                              │
│ ┌─ Public Subnet ─────────────┐    ┌─ Private Subnet ──────────┐ │
│ │ EC2 wp-web                  │    │ RDS MySQL wp-db           │ │
│ │ Apache + PHP + WordPress    │───▶│ 僅 web-sg 可連 3306       │ │
│ │ web-sg：80 對外 / SSH 管理  │    │ Publicly accessible: No   │ │
│ └─────────────────────────────┘    └───────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
          外網無法直接連到資料庫
```

## 為什麼這樣切網段

| 位置 | 放什麼 | 原因 |
|---|---|---|
| Public subnet | WordPress 網站（EC2） | 訪客必須從網際網路連進來看網頁 |
| Private subnet | MySQL（RDS） | 資料庫不需要被外網連線；即使網站被攻擊，攻擊者也不能直接打到資料庫 |

public 與 private 的差別在**路由表**：

- public 路由表有 `0.0.0.0/0 → igw-xxxx`，可以通往網際網路
- private 路由表只有 `10.0.0.0/16 → local`，只能在 VPC 內部互通

## AWS 資源一覽

| 資源 | 名稱 | 說明 |
|---|---|---|
| Region | Asia Pacific (Tokyo) | `ap-northeast-1` |
| VPC | `wp-vpc` | `10.0.0.0/16` |
| Public subnet | `wp-subnet-public1-ap-northeast-1a` 等 | 放 EC2 |
| Private subnet | `wp-subnet-private1-ap-northeast-1a` 等 | 放 RDS，兩個 AZ 組成 subnet group |
| Internet Gateway | `wp-igw` | 讓 public subnet 連外網 |
| NAT Gateway | 無 | 為避免費用，未建立 |
| EC2 | `wp-web` | `t3.micro`、Amazon Linux 2023、8 GB gp3 |
| RDS | `wp-db` | MySQL、Single-AZ、約 20 GB、`Public access = No` |
| DB subnet group | `wp-db-subnet-group` | 只包含兩個 private subnet |
| Security Group | `web-sg` | 入站 HTTP 80（`0.0.0.0/0`）、SSH 22（EC2 Instance Connect） |
| Security Group | `db-sg` | 入站 MySQL 3306，來源只允許 `web-sg` |

## 規格選擇（免費練習取向）

- **EC2 `t3.micro`**：WordPress 練習流量很小，此規格可跑 Apache + PHP，且通常在免費額度內。
- **RDS `db.t3.micro` / Sandbox / Single-AZ / 20 GiB**：練習不需要高可用與大硬碟；選 Production 或 Multi-AZ 會明顯增加費用。
- **不做 NAT Gateway、ALB**：兩者按時計費，核心驗收不需要。

## Security Group 設計

`web-sg`（套在 EC2）：

| Type | Port | Source | 用途 |
|---|---|---|---|
| HTTP | 80 | `0.0.0.0/0` | 讓訪客看網站 |
| SSH | 22 | EC2 Instance Connect prefix list | 用 AWS 網頁終端機管理，不必對全世界開 SSH |

`db-sg`（套在 RDS）：

| Type | Port | Source | 用途 |
|---|---|---|---|
| MYSQL/Aurora | 3306 | **security group `web-sg`** | 只有網站主機能連資料庫 |

這就是題目要求的「SG 串接」：資料庫**不是**對 `0.0.0.0/0` 開放 3306。

> 實作注意：`web-sg` 的 **Outbound 必須允許連外**（預設 All traffic）。若 Outbound 是 0 條規則，EC2 無法下載套件與 WordPress。

## 網站如何連資料庫

WordPress 安裝時填入：

| 欄位 | 值 |
|---|---|
| 資料庫名稱 | `wordpress` |
| 使用者名稱 | `admin` |
| 資料庫主機 | RDS Endpoint（`wp-db....rds.amazonaws.com`） |
| 連接埠 | `3306` |

資料庫主機**不可**填 `localhost`。`localhost` 代表資料庫在同一台 EC2，違反 Web/DB 分離。

## 操作摘要

1. 建立 VPC（public ×2、private ×2，NAT = None）
2. 建立 `web-sg`、`db-sg`
3. 建立只含 private subnet 的 DB subnet group，再建立 RDS（Public access = No）
4. 在 public subnet 建立 EC2，安裝 Apache、PHP、WordPress
5. 瀏覽器開啟 `http://EC2公開IP`，完成 WordPress 安裝並連接 RDS
6. 發布文章，重新整理後確認文章仍在

EC2 上安裝套件的指令（Amazon Linux 2023）：

```bash
sudo dnf update -y
sudo dnf install -y httpd wget php php-fpm php-mysqli php-json php-mbstring
sudo systemctl enable --now php-fpm
sudo systemctl enable --now httpd
cd /tmp
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xzf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/
sudo chown -R apache:apache /var/www/html
sudo systemctl restart httpd
```

登入主機使用 **EC2 Instance Connect**（AWS 網頁黑色終端機），不必下載 SSH 金鑰。

## 驗收對照

| 檢核點 | 本專案作法 | 建議截圖 |
|---|---|---|
| ① VPC 切出 public / private subnet | 4 個 subnet；public 路由有 IGW，private 只有 local | 路由表 Routes |
| ② Web 在 public，外網看得到網站 | EC2 在 public subnet，開 HTTP 80 | 瀏覽器 WordPress 畫面（網址列入鏡） |
| ③ DB 在 private，外網連不到 | RDS Publicly accessible = No；用瀏覽器開 Endpoint 會連不上 | RDS Connectivity：Publicly accessible = No |
| ④ 只允許 Web 的 SG 連 3306 | `db-sg` 來源是 `web-sg`，不是 IP | db-sg Inbound rules |
| ⑤ 發文後重整仍在 | 後台發布文章，前台 F5 | 發文成功 + 重整後仍在 |

## 常見問題

| 狀況 | 原因 | 處理 |
|---|---|---|
| `ERR_CONNECTION_TIMED_OUT` | 瀏覽器走 `https://`，或未開 HTTP 80 | 改用 `http://公開IP`，檢查 web-sg |
| `ERR_CONNECTION_REFUSED` | 網路已通，但 Apache 沒在跑 | 補 Outbound 規則後安裝 httpd |
| 無法建立資料庫連線 | 主機填成 localhost、密碼錯誤、RDS 尚未 Available | 改填 RDS Endpoint，必要時重設 master password |
| 找不到 Tokyo | 停在 IAM 等 Global 頁面 | 先進入 VPC 或 EC2 再切 Region |

## 費用與清理

練習期間選 Sandbox / micro / Single-AZ，並關閉 NAT、ALB。做完請依下列順序刪除，避免持續占用額度：

1. 刪除 EC2 `wp-web`
2. 刪除 RDS `wp-db`（不要建立最終快照）
3. 刪除 DB subnet group
4. 刪除 `web-sg`、`db-sg`
5. 刪除 VPC `wp-vpc`（一併刪除 subnet、路由表、IGW）

密碼、WordPress 後台帳密、AWS 帳號 ID **不要**寫進本 README 或上傳到公開網站。
