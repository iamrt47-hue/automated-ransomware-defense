# Automated Ransomware Playbook & Defense / 自動ランサムウェア演習と検知防御システム

## 1. 概要 / Project Overview
This project simulates an internal ransomware attack within a sandboxed corporate network environment. It serves as a proof of concept demonstrating how security operations centers (SOC) use File Integrity Monitoring (FIM) to detect unauthorized mass data encryption in real-time.

本プロジェクトは、隔離された検証用環境においてランサムウェア攻撃の挙動をシミュレートし、企業向けのSIEM（Wazuh）のファイル完全性監視（FIM）機能を用いて、リアルタイムに不正な大量暗号化通信を検知・防御するプロセスの実証実験（PoC）です。

## 2. システム構成・アーキテクチャ / Lab Architecture

[Chromebook (Kali Linux USB)] ──(Attacker Network)──► [Asus Laptop (Docker Host)]
│
├─► [Victim Web Container]
└─► [Wazuh SIEM Manager]

### コンポーネント仕様 / Environment Specifications

| 役割 (Role) | プラットフォーム (Platform) | 主要ツール (Key Tools) |
| :--- | :--- | :--- |
| **攻撃端末 (Attacker Node)** | Chromebook / Kali Linux | Custom Python Hacking Scripts |
| **検証対象 (Victim Node)** | Asus Laptop / Ubuntu Container | Dummy Enterprise Share Data |
| **検知システム (SIEM Dashboard)** | Asus Laptop / Wazuh Container | File Integrity Monitoring (FIM) |
| **ネットワーク (Network)** | Wi-Fi Hotspot | Isolated Sandbox Network |

## 3. 構築と検証手順 / Implementation Steps

### フェーズ 1: 環境構築 (Phase 1: Environment Setup)
1. Initialize the target nodes using Docker Compose on the Asus Laptop host.
   (Asusホスト側でDocker Composeを実行し、検証環境を自動構築する。)
2. Establish a secure communication bridge over the isolated local network interface.
   (隔離されたネットワーク経由で、各端末間の通信疎通を確保する。)

### フェーズ 2: 攻撃シミュレーション (Phase 2: Attack Simulation)
1. Execute the customized Python attack payload from the Kali Linux Attacker Node.
   (攻撃用端末から、カスタムPythonスクリプトを実行し、ダミーデータを暗号化する。)
2. Trigger rapid file rename and modification signatures inside the target data volume.
   (対象コンテナ内のファイル群に対して、ランサムウェア特有の書き換え処理を発生させる。)

### フェーズ 3: ログ検証 (Phase 3: Log Verification)
1. Analyze the telemetry tracking logs inside the centralized Wazuh SIEM dashboard.
   (Wazuh SIEMのダッシュボードを開き、収集されたシステムログを検証する。)
2. Confirm that file write events generated an automatic high-level severity alert.
   (ファイルの異常書き換えが、高リスクアラートとして正常に検知されたかを確認する。)
