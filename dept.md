# dept: 9

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **9** = major 0 × 30 + minor 1 × 3 + patch 6 × 1
- 5 / 15 パッケージが遅れている、0.6 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 3 | `typescript` | 7.0.2 | 7.1.2 | 0 | 1 | 0 | 0.4 | dev |
| 3 | `vite` | 8.4.1 | 8.4.4 | 0 | 0 | 3 | 0.0 | dev |
| 1 | `@biomejs/biome` | 2.6.10 | 2.6.11 | 0 | 0 | 1 | 0.0 | dev |
| 1 | `@types/node` | 26.6.11 | 26.6.12 | 0 | 0 | 1 | 0.0 | dev |
| 1 | `@types/react` | 19.3.3 | 19.3.4 | 0 | 0 | 1 | 0.1 | dev |

<details>
<summary>最新の依存(10 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `@ijprest/kle-serial` | 0.15.1 | prod |
| `@react-three/fiber` | 9.8.2 | prod |
| `@types/react-dom` | 19.3.0 | dev |
| `@types/three` | 0.187.0 | dev |
| `@vitejs/plugin-react` | 6.3.1 | dev |
| `react` | 19.3.1 | prod |
| `react-dom` | 19.3.1 | prod |
| `three` | 0.187.0 | prod |
| `vitest` | 5.1.2 | dev |
| `zod` | 4.6.7 | prod |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
