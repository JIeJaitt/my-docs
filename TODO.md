# TODO

## 滚动回跳临时方案（activeHeaderLinks: false）

- **状态**：已临时修复（2026-12-20），等上游官方修复后移除
- **现象**：文章页向下滚动时，页面会反复被拉回当前标题顶部（"自己上下滑动"）
- **原因**：`vuepress-theme-hope` 仍注入已废弃的 `router.options.scrollBehavior`，`@vuepress/plugin-active-header-links` 在滚动时通过 `router.replace({ hash })` 更新 URL，触发 `scrollBehavior` 的 `{ el: to.hash }` 把视口滚回标题；VuePress 自带的 `withoutScrollRestoration` 只能跳过 `ScrollRestoration`，跳不过主题注入的 `scrollBehavior`
- **当前配置**：`src/.vuepress/theme.ts` 的 `plugins` 中设置了 `activeHeaderLinks: false`
- **副作用**：目录 / 侧边栏不再跟随滚动高亮当前标题
- **相关 issue**：
  - vuepress-theme-hope#5530（已关闭，维护者给出的临时方案即 `activeHeaderLinks: false`）
  - vuepress-theme-hope#5601（OPEN，rc.112 上仍可复现，含社区 pnpm patch）
  - 我在 #5601 下的询问：https://github.com/vuepress-theme-hope/vuepress-theme-hope/issues/5601#issuecomment-7887704583
- **升级提醒**：以后升级 `vuepress-theme-hope`（当前 `2.0.0-rc.111`，VuePress `2.0.0-rc.32`）时，先确认 #5601 是否已修复并发布正式版；若已修复，删除 `src/.vuepress/theme.ts` 里的 `activeHeaderLinks: false` 及其注释，并验证文章页滚动恢复正常、目录高亮重新跟随
