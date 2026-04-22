# Behavioral Nudge Engine — FitLoop 心理設計ドキュメント

**作成日**: 2026-04-22  
**担当**: Behavioral Nudge Engine エージェント

---

## 1. オンボーディング時の Preference Discovery

### 質問セット（最大5問）

> **設計方針**: 質問はすべて選択式。デフォルト選択状態でバイアスを活用する。

**Q1. トレーニングはいつ派？**
```
○ 朝（6〜10時）
● 夜（18〜22時）  ← デフォルト
○ 昼（12〜14時）
○ バラバラ
```

**Q2. 通知が来たとき、どんな気持ちになりたい？**
```
○ 「よしやるか！」と背中を押してほしい
● 「そっか、行こうかな」とそっと促してほしい  ← デフォルト
○ 「絶対やれ」と強く言ってほしい
○ 通知はなるべく少なくていい
```

**Q3. 今まで筋トレが続かなかった理由は？**
```
○ 忙しくて時間がとれなかった
● やる気が出なかった（気分ムラ）  ← デフォルト
○ 何をすればいいか分からなかった
○ 続けること自体が苦手
```

**Q4. 友だちや仲間の存在は？**
```
○ 競い合いたい・比べたい
● 気にしない・自分のペースで  ← デフォルト
○ 応援されると頑張れる
○ 一人の方が集中できる
```

**Q5. 通知の頻度はどのくらいがいい？**
```
○ 毎日来てほしい
● 週3〜4回くらい  ← デフォルト
○ さぼったときだけ
○ 特別なとき（記録更新など）だけ
```

### ユーザー分類マトリクス

| タイプ | 分類条件 | 通知スタイル |
|--------|----------|-------------|
| **Pusher型** | Q2:「よしやるか！」or Q5:毎日 | 行動促進型・能動的・短文 |
| **Gentle型** | Q2:「そっと促して」or Q5:週3〜4 | 共感型・問いかけ形式・柔らかいトーン |
| **Accountability型** | Q2:「絶対やれ」 | 数値・結果重視・コミットメント強化型 |
| **Minimalist型** | Q2:少なくていい or Q5:さぼった時だけ | マイルストーン限定・週次サマリー中心 |

> **デフォルト推奨設定**: `Gentle型` × `週3〜4回`

---

## 2. Nudgeシーケンス設計（30日間）

### Day 1〜7（導入期）— 信頼構築・ハードルを極限まで下げる

| | 高エンゲージメント | 低エンゲージメント |
|---|---|---|
| **頻度** | 1日1回 | 1日1〜2回 |
| **文体** | 明るく・簡潔・褒め多め | 超低ハードル・プレッシャーゼロ |

**メッセージ例（Pusher型 / Day 2）**
> 「昨日やりきったね。今日も5分だけ始めてみよう 💪」

**メッセージ例（低エンゲージメント / Day 4）**
> 「1回だけでOK。スクワット10回、一緒にやってみない？ それだけでカウントされるよ。」

**主な心理テクニック**: Foot-in-the-door / Progress Principle / Implementation Intention

---

### Day 8〜21（習慣化期）— 「トレーニングする自分」という自己概念の形成

| | 高エンゲージメント（週5回以上） | 低エンゲージメント（週2回以下） |
|---|---|---|
| **頻度** | 週4〜5回 | 週2〜3回 |
| **コンテンツ** | 「先週より+10%の重量」など具体的進捗 | 「前回のあのトレーニング、覚えてる？」 |

**メッセージ例（高エンゲージメント / Day 10）**
> 「10日連続達成中。あなたの継続率はFitLoopユーザーの上位15%です。」

**主な心理テクニック**: Variable Reward / Loss Aversion（ストリーク）/ Identity-based framing

---

### Day 22〜30（定着期）— 外部報酬依存から内発的動機への移行

| | 高エンゲージメント | 低エンゲージメント |
|---|---|---|
| **頻度** | 週3〜4回（あえて減らす） | 週1〜2回 |
| **コンテンツ** | 「次の30日、何を目指す？」 | 「この1ヶ月で変わったこと、ある？」 |

**主な心理テクニック**: Autonomy Support / Narrative Identity / Transition Framing

---

## 3. Celebrationメッセージ設計

### 初回トレーニング完了
- Pusher型: 「やった。始まった。この一歩が、3ヶ月後の自分を作る。」
- Gentle型: 「お疲れさま。今日動いた、それだけで十分。また来てね。」
- Accountability型: 「初日: 完了。ログが刻まれた。次は明日。」

### 連続7日達成
- Pusher型: 「7日間、毎日選び続けた。習慣ってこうやって生まれる。」
- Gentle型: 「1週間続いたね。最初の7日が、いちばん難しいって知ってた？」
- Accountability型: 「連続7日達成。科学的に言うと、ここから習慣の神経回路が育ち始める。」

### 初のPR（自己ベスト更新）
- Pusher型: 「新記録！ベンチプレス75kg、あなた史上最強。」
- Gentle型: 「先月の自分を超えたね。これ、地味にすごいことだよ。」
- Accountability型: 「PR達成: ベンチ +5kg。数字は嘘をつかない。積み上げた証拠。」

### 30日継続達成
- Pusher型: 「30日。毎日選択してきた。これはもう意志の力じゃなく、あなたの一部だ。」
- Gentle型: 「1ヶ月前、今日のことを想像できてた？ あの日の自分が見たら、驚くと思う。」
- Accountability型: 「30日継続率: 上位8%。データが示す通り、あなたはやり続けた。次の30日へ。」

---

## 4. Win-backシーケンス（離脱防止）

> **設計原則**: 責めない / 低ハードル / 文脈の保存 / 選択肢を与える

### 3日サボった場合（夜20時）
```
Gentle型:
「ちょっとお休み中かな？ 記録はそのまま残してあるよ。
気が向いたら、また来て。」

Pusher型:
「3日ぶり！ 今日、5分だけ体を動かしてみない？
ストリークは一度リセットしてOK。また積み上げよう。」
```

### 7日サボった場合（朝9時）
```
「1週間、いろいろあったかな。
でも、あなたが7日前に積み上げたものは消えていない。
『1回だけ』で、また始められるよ。」
```

### 14日サボった場合（夕方18時）
```
「2週間、いろんなことがあったんだね。
FitLoopは何も変わらずここにいる。
もし戻りたくなったとき、また来てほしい。」

// 3日後フォローアップ:
「まだここにいるよ。返事しなくていい。
気が向いたときに、ドアはいつも開いてる。」
```

---

## 5. User Preference Schema（TypeScript型定義）

```typescript
type NudgePersonalityType = "pusher" | "gentle" | "accountability" | "minimalist";
type EngagementPhase = "onboarding" | "habit_forming" | "consolidation" | "long_term";
type EngagementLevel = "high" | "medium" | "low" | "churned";
type WinBackPhase = "none" | "day3" | "day7" | "day14" | "day30plus";

interface TrainingSchedulePreference {
  activeDaysOfWeek: Array<0 | 1 | 2 | 3 | 4 | 5 | 6>;
  preferredNotificationTime: string; // "HH:MM"
  timezone: string; // IANA形式
}

interface NotificationFrequency {
  maxPerWeek: number;
  allowWinBackBoost: boolean;
  allowHighEngagementBoost: boolean;
}

interface MilestoneNotificationPreference {
  firstWorkoutComplete: boolean;
  streakMilestoneIntervalDays: number;
  personalRecordAchieved: boolean;
  monthlyDigest: boolean;
}

interface PersonalizationMetadata {
  activeMessageVariant: "A" | "B" | "C";
  pushOpenRate: number;        // 0.0〜1.0
  notificationToSessionRate: number;
  churnRiskScore: number;      // 0.0〜1.0
  lastUpdatedAt: string;       // ISO 8601
}

interface UserNotificationPreference {
  userId: string;
  nudgePersonality: NudgePersonalityType;
  engagementPhase: EngagementPhase;
  engagementLevel: EngagementLevel;
  winBackPhase: WinBackPhase;
  daysSinceLastActivity: number;
  schedule: TrainingSchedulePreference;
  frequency: NotificationFrequency;
  milestones: MilestoneNotificationPreference;
  personalization: PersonalizationMetadata;
  globalOptOut: boolean;
}

// デフォルト値（Gentle型・週3〜4回ベース）
const DEFAULT_PREFERENCE: Omit<UserNotificationPreference, "userId"> = {
  nudgePersonality: "gentle",
  engagementPhase: "onboarding",
  engagementLevel: "medium",
  winBackPhase: "none",
  daysSinceLastActivity: 0,
  schedule: {
    activeDaysOfWeek: [1, 3, 5], // 月・水・金
    preferredNotificationTime: "19:30",
    timezone: "Asia/Tokyo",
  },
  frequency: { maxPerWeek: 4, allowWinBackBoost: true, allowHighEngagementBoost: false },
  milestones: {
    firstWorkoutComplete: true,
    streakMilestoneIntervalDays: 7,
    personalRecordAchieved: true,
    monthlyDigest: true,
  },
  personalization: {
    activeMessageVariant: "A",
    pushOpenRate: 0,
    notificationToSessionRate: 0,
    churnRiskScore: 0,
    lastUpdatedAt: new Date().toISOString(),
  },
  globalOptOut: false,
};
```

---

## 心理原則の対応表

| 設計要素 | 適用した心理原則 | 根拠 |
|---------|----------------|------|
| デフォルト選択（Q1〜Q5）| Default Effect | Thaler & Sunstein「Nudge」|
| 導入期の極小要求 | Foot-in-the-door | Freedman & Fraser (1966) |
| ストリーク表示 | Loss Aversion | Kahneman & Tversky (1979) |
| 努力への称賛 | Growth Mindset | Dweck (2006) |
| 定着期の通知削減 | Autonomy Support | Deci & Ryan (1985) |
| Win-backの「責めない」設計 | Self-compassion | Neff (2011) |
| Identity framing | Identity-based Habits | Clear「Atomic Habits」|
