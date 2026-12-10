# Crazy Thursday Fan Shrine

一张非官方的「疯狂星期四」粉丝致敬海报：红底、巨字、V我50，纯静态、零依赖、一屏到底。

> 免责声明：本项目与肯德基 / 百胜中国没有任何关联，未使用任何官方商标、图片或素材。文中品牌名称仅用于描述性说明，商标归权利人所有。实际活动请以肯德基官方渠道公示为准。

## 本地预览

```bash
npx edgeone makers dev
```

然后打开 `http://127.0.0.1:8088/`。

## 部署

```bash
PAGES_SOURCE=skills npx edgeone makers deploy -n crazy4 --json
```

## 自定义域名

在 EdgeOne Makers 控制台 → 项目 → 域名管理 → 添加自定义域名 `crazy4.civer.cn`，按弹窗给出的 CNAME 记录值到 DNS 服务商配置解析。若加速区域包含中国大陆，域名需要先完成工信部备案；选择「全球可用区（不含中国大陆）」则不要求备案。
