# 740. Turtle Graphics L-system

カテゴリ: P-art-experimental / トラック: visual

## サマリ
古典 L-system 8 種（Lindenmayer 1968 公知）をタートルグラフィクスで描画する静的 SPA。自動境界フィット、反復 1-7、角度/長さ調整、配色 6 種、SVG/PNG 出力対応。

## 機能
- 8 プリセット:
  - Algae (Lindenmayer 1968 オリジナル A→AB, B→A)
  - Koch Curve (90° F→F+F-F-F+F)
  - Sierpinski Triangle (120° F→F-G+F+G-F, G→GG)
  - Plant (25° X→F+[[X]-X]-F[-FX]+X, F→FF)
  - Dragon Curve (90° X→X+YF+, Y→-FX-Y)
  - Hilbert Curve (90° A→-BF+AFA+FB-, B→+AF-BFB-FA+)
  - Peano Curve (90° 9 文字規則)
  - Gosper Curve (60° A→A-B--B+A++AA+B-, …)
- 反復回数 1-7 スライダ + 安全上限 500,000 文字
- 角度・基準長・線幅 個別調整
- 配色 6 種（位置依存 HSL グラデ）
- 自動境界フィット（プリセット切替時も最適位置）
- PNG 出力 / SVG 出力（ベクター）
- 展開文字列長 / 描画ステップ数 / 規則 表示
- localStorage に preset/iter/palette を永続化

## 使い方
1. プリセットを選ぶと角度・長さ・反復が自動セット
2. 反復回数 1-7 で複雑度を調整
3. 角度を変えると独自バリエーション
4. 線幅・配色で見た目を調整
5. PNG / SVG ボタンで保存

## アルゴリズム
- L-system 展開: 反復ごとに各文字を規則で置換
- タートル命令:
  - F, G, A, B (drawChars): 前進＋線描画
  - +: 左回転（angle 度）
  - −: 右回転（angle 度）
  - [ ]: 状態 push / pop（位置・角度をスタック保存）
  - その他: no-op
- 自動フィット: 全ステップを 1 度走査して境界を求め、margin 30px で center fit

## 注記
- 静的 SPA・外部送信ゼロ・Tailwind CDN のみ
- 古典アルゴリズム（公知・Lindenmayer 1968, Prusinkiewicz 1990）のみ使用
- localStorage キー prefix: `app740-lsys-`
