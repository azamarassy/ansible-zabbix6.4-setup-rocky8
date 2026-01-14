# Zabbix Server Setup Ansible Playbook

Rocky Linux 8 上に Zabbix 6.4 および MariaDB 10.5 を自動インストール・設定するための Ansible Playbook です。  
学習用サーバーまたはサーバーの前段に Palo Alto などの物理ファイアウォール（NGFW）が設置されているサーバーなどFirewalldやSELinuxを無効にしても問題ない環境を前提とします。

## 概要

このPlaybookは、OSインストール直後のサーバーに対して以下の設定を自動的に行います。

* SELinux / Firewall の無効化
* MariaDB 10.5 のインストールと初期設定
* Zabbix 6.4 (Server, Agent, Web) のインストール
* データベーススキーマのインポートと構成ファイルの修正

## 前提条件

* **OS**: Rocky Linux 8
* **Ansible**: 2.9 以上推奨
* **依存パッケージ**: 管理対象サーバーに `python3-PyMySQL` がインストールされている必要があります。

## 使い方

### 1. リポジトリのクローン

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. 機密情報の準備 (Ansible Vault)

セキュリティのため、DBパスワードは暗号化して管理します。`vars/secrets.yml`を作成し、暗号化します。

```bash
# ファイルの作成と暗号化
ansible-vault create vars/secrets.yml
```

ファイル内には以下を記述してください：

```yaml
vault_db_password: "あなたの設定したいパスワード"
```

### 3. Playbookの実行

実行時にVaultのパスワードを要求するフラグを付けて実行します。

```bash
ansible-playbook -i your_inventory_file setup_zabbix.yml --ask-vault-pass
```

---

## 手順とAnsibleモジュールの対応表

手動による構築手順と、本Playbookで使用しているAnsibleモジュールの対応は以下の通りです。

| 手順項目 | 実行コマンド（例） | Ansible モジュール | 備考 |
| --- | --- | --- | --- |
| **SELinux 無効化** | `vi /etc/selinux/config` | `selinux` | `state: disabled` で設定ファイルを書き換えます。 |
| **Firewall 無効化** | `systemctl disable firewalld` | `systemctl` | 停止（stopped）と無効（enabled: no）を同時に指定。 |
| **再起動** | `reboot` | `reboot` | 再起動が完了し、SSHが繋がるまで自動で待ちます。 |
| **パッケージ更新** | `yum update` | `dnf` | `name: "*"` と `state: latest` で全更新を意味します。 |
| **MariaDB 設置** | `dnf module install mariadb:10.5` | `dnf` | `@module:stream` 形式でインストール可能。 |
| **MariaDB 起動** | `systemctl enable --now mariadb` | `systemctl` | `state: started` かつ `enabled: yes`。 |
| **Zabbixリポジトリ追加** | `rpm -Uvh ...` | `dnf` | URLを直接指定してインストール可能です。 |
| **PHP切り替え** | `dnf module switch-to php:7.4` | `shell` | 複雑なモジュール切り替えは `shell` で確実に実行。 |
| **Zabbixインストール** | `dnf install zabbix-...` | `dnf` | リスト形式で複数のパッケージを一括指定。 |
| **DB/ユーザー作成** | `mysql` (CREATE DATABASE...) | `mysql_db` / `mysql_user` | SQLを直接書かずに設定可能です。 |
| **スキーマ作成** | `zcat ...  mysql ...` | `shell` | ファイル存在確認(`creates`)を付けて二重実行を防ぎます。 |
| **Configファイル修正** | `vi /etc/zabbix/...` | `lineinfile` | `regexp` で検索し、特定の行を置換・追記します。 |
| **サービス一括起動** | `systemctl restart ...` | `systemctl` + `loop` | `loop` を使うことで複数のサービスを効率よく処理。 |

---

## 補足事項

1. **MySQLモジュールの依存**:
`mysql_db` などのモジュールを動かすには、管理端末（または対象サーバー）に `python3-PyMySQL` 等が必要です。
2. **ブラウザ操作**:
ブラウザでの初期設定（言語、タイムゾーン設定等）は、インストール後にGUIから行う必要があります。
※ `zabbix.conf.php` を `template` モジュールで配布することで、このステップを自動化することも可能です。
