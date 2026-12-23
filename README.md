# taptap-demo-engine-exports

TapTap 开发者中心「GitHub 仓库关联」联调测试仓库（**公开仓库 · 主流引擎 Web 导出与压缩包怪癖全集**）。

## 分支场景（仓库目录 / 自动识别）

| 分支 | 引擎模拟 | 关键特征 | 预期行为 |
| --- | --- | --- | --- |
| `main` | **Unity WebGL** | 含 `Build/game.data.br`、`Build/game.wasm.gz`、`Build/game.framework.js.unityweb` | 自动识别根目录，放行 `.br`/`.gz`/`.unityweb` 压缩资源后缀 |
| `godot-web` | **Godot 4 Web** | 根目录含 `project.godot` 源码标记，导出在 `web-build/`（含 `.pck` / `.wasm`） | `auto` 跳过根目录、精准识别 `web-build/` |
| `cocos-web` | **Cocos Creator Web** | 导出在两层目录 `build/web-mobile/`（含 `.atlas` / `.plist` / `.fnt` / `.bin`） | `auto` 识别两层路径 `build/web-mobile/` 并放行引擎资源格式 |

## Release 场景（压缩包边界与拦截）

| Tag | 附件 | 覆盖场景 | 预期行为 |
| --- | --- | --- | --- |
| `v1.0.0` | `unity-webgl-v1.0.0.zip` | 标准 Unity WebGL ZIP | 成功 |
| `macos-v1.0.0` | `macos-finder-h5.zip` | macOS Finder 右键压缩包（含 `__MACOSX/`、`._index.html` 与外包一层 `my-game/` 目录） | 自动剔除 `__MACOSX`/`._*` 并剥离外层目录后成功 |
| `lfs-v1.0.0` | `h5-with-lfs-pointer.zip` | 含 Git LFS 指针文件（`assets/hero.png`） | 精准拦截「H5 成品含 Git LFS 指针」 |
| `symlink-v1.0.0` | `h5-with-symlink.zip` | 含 Unix 符号链接（`evil.js`） | 精准拦截「H5 成品含符号链接」 |
