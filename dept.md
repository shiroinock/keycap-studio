# dept: 66

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **66** = major 2 × 30 + minor 1 × 3 + patch 3 × 1
- 5 / 15 パッケージが遅れている、0.4 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 30 | `@types/three` | 0.187.0 | 0.188.0 | 1 | 0 | 0 | 0.1 | dev |
| 30 | `three` | 0.187.0 | 0.188.0 | 1 | 0 | 0 | 0.1 | prod |
| 3 | `@vitejs/plugin-react` | 6.3.1 | 6.4.0 | 0 | 1 | 0 | 0.1 | dev |
| 2 | `vite` | 8.4.4 | 8.4.6 | 0 | 0 | 2 | 0.0 | dev |
| 1 | `@biomejs/biome` | 2.6.11 | 2.6.12 | 0 | 0 | 1 | 0.0 | dev |

<details>
<summary>最新の依存(10 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `@ijprest/kle-serial` | 0.15.1 | prod |
| `@react-three/fiber` | 9.8.2 | prod |
| `@types/node` | 26.6.12 | dev |
| `@types/react` | 19.3.4 | dev |
| `@types/react-dom` | 19.3.0 | dev |
| `react` | 19.3.1 | prod |
| `react-dom` | 19.3.1 | prod |
| `typescript` | 7.1.2 | dev |
| `vitest` | 5.1.2 | dev |
| `zod` | 4.6.7 | prod |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
