# 課金DSL (Billing DSL) 構想案

## 1. コンセプト: "Billing as Code"
アプリケーションのソースコード内に複雑に絡み合う「課金・決済ロジック」を切り離し、宣言的な構文（DSL）で定義できるようにする仕組み。
ビジネス側（PMやセールス）の頻繁な料金体系の変更要求に対し、エンジニアがコードを改修するのではなく、**DSLの変更のみで柔軟かつ安全に即応できる**状態を目指す。

## 2. 解決する課題
* **コードの複雑化:** 「基本料金＋従量課金＋超過料金＋日割り」などの計算ロジックによるスパゲッティコード化の防止。
* **テストの工数:** 料金プラン追加時の膨大なテスト工数と、エンバグ（請求ミス）のリスクの低減。
* **ビジネスの俊敏性低下:** 「新しい料金プランのABテストを行いたい」といったビジネス側の要求に対する実装リードタイムの短縮。

## 3. 課金DSLがカバーする主な要素
課金モデルを構成する以下の要素を、DSLのパラメータとして抽象化する。

* **Billing Cycle（請求周期）:** 月額、年額、一括など。
* **Base Charge（基本料金）:** 固定費用の定義。
* **Metering / Usage（従量課金）:** ユニットあたりの単価、または段階的（ティア制）な単価設定。
* **Trial / Discount（無料期間・割引）:** トライアル日数や、初回のみの割引適用。
* **Proration（日割り計算）:** プラン変更時の日割り計算の有無（ON/OFF）。

---

## 4. 記述例（シンタックスのイメージ）
※インフラ構築で使われるHCL (HashiCorp Configuration Language) のような、宣言的で読みやすい構文を想定。

```hcl
// プロプランの定義
plan "pro_tier" {
  name          = "Pro Plan"
  billing_cycle = "monthly"
  currency      = "JPY"
  proration     = true

  // 基本料金
  base_charge {
    amount = 5000
  }

  // 従量課金（APIリクエスト数に基づくティア制）
  metered_charge "api_requests" {
    type = "tiered"
    tiers = [
      { up_to = 10000,       price_per_unit = 0 },  // 1万回までは無料
      { up_to = 50000,       price_per_unit = 2 },  // 5万回までは1回2円
      { up_to = "unlimited", price_per_unit = 1 }   // それ以降は1回1円
    ]
  }

  // 初回特典
  trial {
    days = 14
  }
}


