自 [`56e5cd5`](https://github.com/syzoj/syzoj/commit/56e5cd531573ae739242a3744e62d106aa96722b) 起，SYZOJ 网站端开始使用 TypeORM（代替原有的 Sequelize）来操作数据库。TypeORM 的数据库结构自动迁移程序可能会丢失数据，因此 SYZOJ 要求手动迁移数据库数据。

首先，确保数据库结构已更新到 [`d1d0193`](https://github.com/syzoj/syzoj/commit/d1d019383e5cb0c96ed2191f900970654e4055c0) 版本（可参考[更新指南 · 迁移到 TypeORM 前](更新指南#迁移到-typeorm-前)，这是使用 Sequelize 的最后一次数据库改动），并确保没有对数据库进行过其它结构的修改。

迁移前请先关闭 SYZOJ 网站端，并且**强烈建议在迁移前备份数据！**

进入 MariaDB 命令行，执行以下命令：

```mysql
USE `syzoj`;
RENAME TABLE `comment` TO `article_comment`;
DROP TABLE `custom_test`;
DROP TABLE `waiting_judge`;
```

退出并使用以下命令导出数据：

```bash
mysqldump --complete-insert --no-create-info syzoj > backup.sql
```

重新进入 MariaDB 命令行，执行以下命令重建数据库：

```mysql
DROP DATABASE `syzoj`;
CREATE DATABASE `syzoj` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

将配置文件中的 `db.migrated_to_typeorm` 设置为 `true` 并启动 SYZOJ 网站端，TypeORM 将自动创建数据表。

在 MariaDB 命令行中导入数据：

```mysql
SOURCE backup.sql;
```

另外，可能还需要一些细节上的修正，这大多是由一些历史遗留问题引起的：

```mysql
UPDATE `judge_state` SET `language` = NULL WHERE `language` = "";
UPDATE `judge_state` SET `code_length` = LENGTH(`code`) WHERE `language` IS NOT NULL;
```

执行到此处时，SYZOJ 已能够运行。此时运行迁移脚本 `migrates/build-statistics.js` 来建立 `SubmissionStatistics` 表：

```bash
node migrates/build-statistics.js
```

迁移脚本正常退出后即迁移完成。