EN365 V0.2.5 — Cloud Sync / 云同步

1. 旧版手机和电脑各自在 Plan 中导出 JSON 备份，保留在私人设备上，不要上传 GitHub。
2. 解压本包，把六个文件上传到现有 EN365 GitHub 仓库根目录，覆盖旧文件；Commit changes，等待 Pages 部署。
3. 打开原网址 https://lin23-qt.github.io/EN365/，确认 V0.2.5。先在主要学习设备打开“云同步 · 登录”，用 Supabase Authentication > Users 中建立的个人账号登录（不是数据库密码）。等待“已同步”。
4. 另一台设备联网打开同一网址或已安装的主屏幕 App，使用同一账号登录。若它已有学习记录，程序将尝试合并；冲突会暂停同步。先下载双方备份，再选择冲突部分保留本机或云端。不同日期可独立合并，同一个日期的课程记录作为整体处理；学习起始日期不同且两边都有进度时需要选择整份记录。
5. 自动同步：前台打开、重新联网、离开输入框后以及前台约每15秒尝试同步。不保证 App 关闭后的后台同步。离线继续学习，联网后同步；请在切换设备前确认“已同步”。每台设备建议仅打开一个标签页。
6. 退出登录保留本地学习数据。不要在公共设备登录。账户密码、认证令牌不写进代码和备份。发布的程序仅含 Supabase 项目地址与 Publishable key。
7. 安全：在 Supabase SQL Editor 执行下列只读检查，应返回 true / false / false / false / true / true / true。
SELECT relrowsecurity AS rls_enabled,
 has_table_privilege('anon','public.en365_progress','SELECT') AS anon_read,
 has_table_privilege('anon','public.en365_progress','INSERT') AS anon_insert,
 has_table_privilege('anon','public.en365_progress','UPDATE') AS anon_update,
 has_table_privilege('authenticated','public.en365_progress','SELECT') AS auth_read,
 has_table_privilege('authenticated','public.en365_progress','INSERT') AS auth_insert,
 has_table_privilege('authenticated','public.en365_progress','UPDATE') AS auth_update
FROM pg_class WHERE oid='public.en365_progress'::regclass;
确保三条个人访问策略仍存在；关闭 Allow new users to sign up。
8. 本版集中开发云同步，原 V0.2.4 的教材内容未扩展。模拟 API 测试通过；未实际登录你的 Supabase，也未在真实 iPhone 或真实浏览器完成联调。
