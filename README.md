# gamma_turret_pcb

## 役割

砲塔側の制御基板。M5Stack Stamp-P4（ESP32-P4）を載せ、CAN 2 系統、射出 ESC の PWM 2ch、装填サーボの半二重 UART、上位コントローラとの UART、IMU を 1 枚にまとめる。

## 主要部品

| 部品 | 型番 | 用途 |
|---|---|---|
| マイコンモジュール | M5Stack Stamp-P4（ESP32-P4） | 制御。ピンソケットで差し替え可 |
| CAN トランシーバ | MCP2562-E/P × 2 | CAN1（砲塔・ジンバル系）、CAN2（車体系） |
| レギュレータ | M78AR05-1 | 24V → 5V（Stamp-P4 用） |
| IMU | BNO055 | 姿勢。UART 接続 |
| 24V コネクタ | AMASS XT30PW-M × 2、XT30PW-F × 1 | 24V 入力、外部 DCDC への往復 |
| CAN / ESC 信号 | JST PH S2B-PH-K × 4 | CAN1、CAN2、射出 ESC 左右 |
| ESC 電源 | JST XH S2B-XH-A × 2 | 射出 ESC 左右 |
| サーボ / 上位 UART | JST XH S3B-XH-A × 2 | ST3215（半二重）、上位コントローラ |
| CAN 終端抵抗 | 120 Ω × 2 | CAN1 / CAN2 |
| 表示・操作 | LED × 6、タクト SW × 2 | 電源 / デバッグ / アクティビティ、BOOT / RESET |

回路図は [gamma_turret.pdf](./gamma_turret.pdf)、部品表は [bom.csv](./bom.csv)、3D は [gamma_turret.step](./gamma_turret.step)。
設計時の検討は [docs/](./docs/) に、旧 STM32 版の設計は [old_design/](./old_design/) に残している。

## 運用上の注意

### v1.0

- 電源 LED（D1）のアノード側が未配線。ジャンパ線でつないで使う
- Stamp-P4 の USB-C から基板の 5V 系へ電流が流れる。USB だけで 5V 系（CAN トランシーバ、LED、UART）が動く。24V を切っても USB をつないだままだと、5V 系から 24V 系へ電圧が回り込む。24V を切るときは USB-C も抜く

### BNO055 モジュールのジャンパ

BNO055 は秋月電子のモジュール（AE-BNO055-BO）を UART モードで載せる。ジャンパは、J3 と J4 を接続、J5 を除去、J2 を開放にする。

J3 と J5 が同時に閉じていると、モジュールの電源出力が GND に短絡してレギュレータが発熱し、モジュールが壊れる。次の順で作業する。

1. 先に J5 のはんだを完全に除去し、無電源で J5 の両パッドの間が開放であることを確認する
2. J3 にはんだを盛る
3. 無電源で、モジュールの VOUT（ピン 8）と GND の間が高抵抗であることを確認してから、基板に挿す

経緯は [docs/2026-10-18-v1.0-power-on.md](./docs/2026-10-18-v1.0-power-on.md) にある。

## ライセンス

© Rabbits Robotics、[CERN-OHL-P-2.0](./LICENSE)。
