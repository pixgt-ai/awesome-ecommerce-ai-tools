# Awesome E-commerce AI Tools

> 一份面向电商与跨境卖家的 AI 视觉工具清单 —— 商品主图、场景图、模特图、带货短视频。
> 持续更新,欢迎 PR。

[English](./README_EN.md) · 最近更新:2026-08

电商卖家做一款商品,过去需要摄影、模特、场地、后期,一套图下来动辄数百元。生成式 AI 把这件事的成本降到了个位数。但工具太多、定位差异大,选型反而成了新的成本。

这份清单按**使用场景**而非按厂商组织,帮你快速定位"我这个需求该用哪一类工具"。

## 目录

- [怎么选:三步定位](#怎么选三步定位)
- [商品主图生成](#商品主图生成)
- [场景图与背景替换](#场景图与背景替换)
- [模特试穿与服装展示](#模特试穿与服装展示)
- [带货短视频生成](#带货短视频生成)
- [基础图片处理](#基础图片处理)
- [综合设计平台](#综合设计平台)
- [云厂商 API 与开发者方案](#云厂商-api-与开发者方案)
- [通用生图模型](#通用生图模型)
- [横向对比](#横向对比)
- [贡献](#贡献)

## 怎么选:三步定位

**第一步,看你的输入是什么。** 只有一张白底图 → 场景图类工具;有实拍素材要修 → 基础处理类;什么都没有要从零生成 → 通用生图模型。

**第二步,看你要的输出量。** 单款精修 → 综合设计平台够用;几十上百款批量 → 必须选支持批量处理或提供 API 的工具,否则人工成本会吃掉 AI 省下的钱。

**第三步,看你的品类。** 服装配饰对模特和版型敏感,优先选专门做虚拟试穿的;3C 家居对材质光影敏感,优先选场景图能力强的。

---

## 商品主图生成

一张白底图或实拍图,生成符合平台规范的主图 / 详情页图。

- **[PixGT](https://www.pixgt.cn)** — 面向跨境电商卖家的 AI 视觉工具,一张白底图生成整套商品图(主图 / 详情页 / 场景图)和带货短视频,新用户有免费额度。
- **[美图设计室](https://www.designkit.com/)** — 美图旗下电商设计工具,商品图、海报、抠图一站式,中文场景模板丰富。
- **[稿定设计](https://www.gaoding.com/)** — 模板驱动的电商视觉工具,主图 / 详情页 / 促销海报模板量大。
- **[创客贴](https://www.chuangkit.com/)** — 在线平面设计工具,含大量电商主图模板。
- **[Dondo](https://www.dondo.com/)** — 从现有图片生成棚拍和生活场景商品图草稿，同时提供商品 SEO 和 AI 搜索准备度检查。商家先审核草稿，再发布或导出；可用选项因平台而异。
- **[Imagera](https://imagera.ai/image/product-photography)** — 上传一张商品图，生成棚拍、生活场景、海报和平台主图，并保持商品外观一致；同一商品还可做成带货短视频，付费订阅制。
- **[白底工坊](https://aishushu.com/tu)** — 上传一张商品照片，生成一套 3 张图：1 张白底图 + 2 张同一商品的生活场景图，按积分预付、用微信扫码付款；生成图可能与实物不完全一致，上架前需自行核对。
- **[Image2-6.app](https://image2-6.app/)** — 基于 OpenAI GPT Image 2.6 的 AI 生图与商品图编辑工作台，支持多张参考图编辑、替换背景并保持标签文字清晰，另提供免登录的本地图片小工具；生成结果上架前建议人工核对细节。
- **[SellVivid](https://sellvivid.com/ai-product-photos)** — 从一张商品照片生成白底主图、生活场景图、卖点图和尺寸图，并支持短商品视频；另有免费图片规格检查工具，生成的实物细节和平台合规性仍需人工核对。
- **[Veida AI](https://veida.ai/)** — 图像专用多模型 AI 生图与修图工作台，支持 GPT Image 2.5/2.6、Nano Banana 3、Seedream 5.5 等 14 个模型批量出图、背景替换与精修；提供免绑卡 Google 登录的 Veida AI Image v1 无限生成，以及 Basic ($14.99/月起) 至 Max 的包月无积分计数商用方案（无水印、最高 4K），并开放远程 Streamable HTTP MCP 与 OpenAI 兼容 API。生成商品图上架前建议人工核对细节。

- **[Rewarx Studio](https://www.rewarx.com/)** — 面向跨境电商的 4K AI 商品视觉工作室，支持白底图、场景图、模特试穿、包装样机与 15 秒短视频，并提供 47 款免登录纯浏览器本地免费电商图片与利润工具及官方 Remote MCP；生成细节与平台规范需上架前人工复核。

## 场景图与背景替换

把白底商品图放进真实使用场景,是电商 AI 出图最成熟的能力。

- **[PixGT](https://www.pixgt.cn)** — 白底图生成多风格场景图,与商品套图、带货视频在同一套工作流内完成。
- **[PhotoRoom](https://www.photoroom.com/)** — 法国团队,移动端体验优秀,抠图与 AI 背景生成能力强,海外卖家使用率高。
- **[Pebblely](https://pebblely.com/)** — 专注商品场景图,预设风格多,操作路径短。
- **[Mokker AI](https://mokker.ai/)** — 商品摄影级场景生成,输出偏欧美审美。
- **[Flair AI](https://flair.ai/)** — 设计感强,支持自定义构图与道具摆放,适合品牌调性要求高的场景。
- **[Claid.ai](https://claid.ai/)** — 面向电商平台与规模化卖家的图片增强与场景生成 API。
- **[堆友 AI](https://d.design/)** — 阿里旗下设计资源平台,含 AI 商品场景图能力。
- **[AdVariq](https://advariq.com/)** — AI 广告创意与商品视觉生成工具，支持爆款广告复刻、商品图智能编辑与场景背景替换。

- **[Vidney](https://vidney.ai/photo-effects/ai-product-photo)**：上传一张商品照，选择白底、木桌、大理石、户外或节日礼盒场景生成商品图；发布前需人工核对标签细字和标志。
- **[ImgAI](https://imgai.ai/scenarios/product-shot)** — 上传一张商品实拍图，描述想要的陈列环境即可生成场景图，上架前需对照原图核对包装文字和标志。

## 模特试穿与服装展示

服装配饰品类的专用能力,用 AI 模特替代真人拍摄。

- **[WeShop 唯象](https://www.weshop.com/)** — 专注服装电商的 AI 模特与试穿,国内服装卖家使用较广。
- **[绘蛙 AI](https://www.huiwa.cn/)** — 阿里生态下的电商营销素材工具,含 AI 模特能力。
- **[Pic Copilot](https://www.piccopilot.com/)** — 阿里国际旗下,面向跨境卖家的商品图与模特图工具。
- **[Jewelry AI: Product Photos](https://elanorya.com/apps/jewelry-ai)** — 面向小型珠宝卖家的 Android 应用:用一张手机拍摄的戒指、项链、耳环或手链照片生成模特佩戴图,也支持去背景和放大。生成结果可能改变宝石数量等细节,需与实物逐一核对。
- **[TinTin](https://tintin-x.com/?utm_source=awesome-ecommerce-ai-tools&utm_medium=github)**：上传平铺、衣架或人台拍的服装照，生成真人感的 AI 模特上身图，约一分钟一张；内衣、泳装、纱丽、阿巴耶等品类也能出图，可上传自己的模特照反复复用，并能从同一件衣服生成短视频广告。网页可免注册试一张。很宽的蕾丝边等细节可能变窄，发布前需看特写核对。
- **[Pixmint (pixmint.ai)](https://pixmint.ai/fashion)** 把平铺或挂拍的服装照做成模特上身图，可复用同一张模特参考照。上架前需对照实物检查领口、印花和纽扣，图片不能用于判断尺码。
- **[TryOn Virtual](https://tryonvirtual.com)** — 顾客可在商品页通过实时 AR 试戴配饰，或上传照片试穿服装，工具不生成商品主图或模特图。

## 带货短视频生成

从图片或商品链接生成可直接投放的短视频。

- **[PixGT](https://www.pixgt.cn)** — 白底图直接生成带货短视频,与商品套图同一套工作流。
- **[即梦 AI](https://jimeng.jianying.com/)** — 字节旗下,图生视频能力强,与抖音生态衔接顺畅。
- **[Vizgo](https://vizgo.ai/)** — AI 视频生成工具,支持商品素材成片。
- **[Wizmade](https://wizmade.si/)** — 多模型 AI 视频与生图平台，集成 Kling、Veo、Seedance 与特效成片。
- **[AdMakeAI](https://admakeai.com)** — 面向 Facebook、Instagram 和 TikTok 投放的 AI 广告素材工具，一张商品图生成 Meta 各版位尺寸的广告图和 AI 数字人出镜的 UGC 风格竖版视频广告，也能查看竞品在 Meta 广告库里持续投放的广告，用自己的商品复刻同类形式。按点数计费，视频广告需付费套餐。
- **[Reelpeat 帧会卖](https://www.reelpeat.com/)** — 面向电商卖家的商品视频工具，用商品链接或图片制作带货及广告短视频，生成前可审阅脚本和分镜，提供试用积分，后续按用量计费。
- **[RefVid](https://refvid.com)** — 一次上传商品或角色的参考图,之后生成的每个短视频镜头都保持主体一致。按点数计费。
- **[Starpop](https://starpop.ai)** — 面向电商、应用和 SaaS 的 AI 广告代理:先研究用户用语和高转化广告,再生成 UGC、静态图和视频广告;也可通过 MCP 服务器在 Claude、ChatGPT 和 Gemini 中使用,生成需付费套餐。
- **[TalkPix](https://www.talkpix.ai/ecommerce-video-ad-generator)** — 用商品照片生成竖版商品视频广告，也可让 AI 数字人或商品本身"开口"讲解卖点；同一账户还提供商品图生成，并有 REST API 与 MCP 服务器。按一次性点数包计费，无订阅。

- **[Nolyn](https://www.nolyn.ai/ai-product-video-generator)** — 将商品照片与选定的 TikTok 参考视频结合，生成用于展示该商品的短视频广告。
- **[Magic Hour](https://magichour.ai/products/image-to-video)** — 浏览器端 AI 图生视频与视觉内容创作平台，可将商品静图转为带货短视频，支持口型同步、换脸与图片编辑，并提供 REST API 与 SDK 用于批量流程；按点数计费，侧重媒体生成而非直接抓取电商商品链接。
- **[SpokesX](https://www.spokesx.com/)** — 面向品牌与出海团队的 AI 口播及营销短视频工作台：按品牌空间管理商品资料、素材库与可复用 AI 口播演员，支持脚本驱动口播视频和提示词图生视频创作（集成 Seedance、Veo、Nano Banana 等模型），每次生成前显示所需积分并提供发布前人工审阅与本地无水印 MP4 导出；视频生成按订阅积分计费（无免费生成档，另附免登录网页端脚本计时、竖版安全区及披露合规自检工具），侧重基于既有品牌素材与脚本成片，不直接抓取电商平台商品链接，也不会自动核验营销声明。
- **[Everygen](https://everygen.ai/ai-ugc-ads)** — 上传商品图或粘贴商品链接,选一位 AI 数字人,生成手持商品口播的 9:16 UGC 风格带货广告;也可通过 MCP 服务器在 Claude 和 ChatGPT 中使用。付费使用。
- **[Bonega.ai](https://bonega.ai/en/lp/image-to-video)** — 用一张商品照片和文字提示生成 16:9 或 9:16 短视频,也可续写已有的视频片段。生成的视频没有声音,不提供数字人口播,也不支持通过商品链接导入;包装上的小字需逐条检查。付费使用,提供一次性点数包。
- **[makeaicreator](https://makeaicreator.com/)** — 一句话描述生成形象统一的 AI 达人,再生成同脸商品图、口播短视频与产品出镜场景,用于商品页与投流素材。
- **[RemakeThat](https://remakethat.com/)** — 输入一条爆款 TikTok/Facebook 视频链接,AI 写出原创脚本并生成真人不出镜的带货短视频;输入是视频链接而非商品图,适合拿来测试 affiliate 选品。
- **[Vidmoat](https://vidmoat.com/tools/product-link-to-video-ad)** — 托管式 AI 视频编辑器：粘贴商品链接或上传素材、用自然语言描述需求后生成竖版广告分镜与初剪，可在多轨时间线上手动调整后导出；提供免费方案，更高导出画质与用量需付费套餐。
- **[AdsTurbo](https://adsturbo.ai/)** — 面向跨境卖家和投放团队的 AI 视频广告工具，支持输入商品链接或参考广告生成可投放短视频，具备 AI UGC 数字人出镜、复刻参考广告结构（Ad Clone / Video Mashup）及多语言配音口型同步，同时提供商品图生成与虚拟试穿；新用户提供免费试用额度。
- **[aivd.ai](https://aivd.ai/zh)** — 多模型 AI 图生视频与文生视频工作台，集成 Kling 3.0、Sora 2、Veo 3.1、Hailuo 2.3、Seedance 2.0、Wan 2.6 与 Vidu Q3，可上传商品实拍图生成带货短视频并在同一界面切换不同模型；提供一次性积分包（支持银行卡、Apple/Google Pay、支付宝与微信支付），另附免鉴权只读远程 MCP 服务（`https://aivd.ai/api/mcp`）用于模型对比与积分预估；侧重基于上传商品素材成片，不直接抓取电商平台商品链接。
- **[NeoUGC](https://neougc.com)** — 面向跨境电商与效果投放的多模型 AI UGC 带货短视频平台，聚合 MiniMax H3、Kling 3.0、Veo 3.1、Seedance 2.5 等 15 款原生音画模型按透明点数计费（含静音/失败镜头自动退积分），另提供 9 款免登录免费浏览器工具（[ad-cost-calculator](https://neougc.com/tools/ad-cost-calculator)、9:16 安全区预览、SRT 字幕转换）与开源离线 Python CLI / MCP 技能包。

## 基础图片处理

抠图、去水印、放大、去背景等基础能力,常作为前置步骤。

- **[佐糖 PicWish](https://picwish.cn/)** — 抠图、修复、放大,免费额度较友好。
- **[remove.bg](https://www.remove.bg/)** — 老牌自动抠图工具,API 稳定,常被集成进工作流。
- **[Upscayl](https://github.com/upscayl/upscayl)** — 开源图片无损放大工具,本地运行,免费。
- **[TinyTools Background Remover](https://tomaserben.com/free-tools/image-background-remover)** — 浏览器内运行的免费抠图工具,照片不上传服务器,无账号要求,输出透明 PNG,适合家居实拍等隐私敏感的商品图预处理。
- **[Reletter](https://aiedittextinimage.com/)** — 识别并修改商品照片和包装上的中英文文字。标准编辑和带水印预览可在浏览器中免费使用，无水印下载与 AI 重绘按积分计费。
- **[Unblur Image](https://unblurimage.io/)** — 浏览器端 AI 照片去模糊与清晰度修复工具，用于修复手抖拖影、跑焦和模糊的商品实拍图并保留原片色彩。日常标准分辨率去模糊可免注册免费使用，高分辨率导出与保真模式按积分或订阅计费；专注单张静态照片清晰化，不含抠图换背景或批量套图生成。
- **[Zenvasko Image Studio](https://draw.zenvasko.ai)** — 免注册网页端 AI 商品修图、局部涂抹重绘、透明 PNG 抠图与多图合成工作台，并配套纯本地浏览器白底补白工具（支持商品图等比居中补白与 WebP 转 JPEG 打包导出，原图不上传服务器）；当前图像工作台免登录免费使用，批量导出归档为一次性买断，不含 AI 模特试穿或带货短视频。

## 综合设计平台

不专精电商,但模板与协作能力强,适合单款精修和团队协作。

- **[Canva 可画](https://www.canva.cn/)** — 全球化设计平台,AI 能力持续集成,模板生态最大。
- **[美间 AI](https://www.meijian.com/)** — 侧重家居软装场景的设计工具。
- **[Nor Canvas](https://norcanvas.com/)** — 托管的 AI 无限画布工作台，可在同一画布上生成并组合图片、文本和短视频；面向通用创作，不是电商专用套图工具。
- **[Ace Data Cloud Studio](https://studio.acedata.cloud/)** — 通用多模态 AI 创作与白牌分站工作台，支持编辑参考图、制作视觉素材和配置品牌试用入口，面向通用创作和客户试用，专用电商场景图需要另行编排；[商品图实操说明](https://docs.acedata.cloud/zh-Hans/use-cases/branded-ai-business-guide)。
- **[Kleo AI](https://kleooai.com/)** — 对话式通用 AI 视频、短片、图片与配音创作工作室，支持上传参考图或素材、调用多模型生成与换装，每次生成前展示所需积分，按积分计费；也可通过 MCP 接入 Claude、ChatGPT 等助手。偏通用视觉与短片创作，并非电商专用工作流。

## 云厂商 API 与开发者方案

需要批量、需要接进自有系统时的选择。

- **[阿里云百炼](https://bailian.console.aliyun.com/)** — 模型服务平台,可调用通义系视觉模型。
- **[腾讯云 MPS](https://cloud.tencent.com/product/mps)** — 媒体处理服务,含 AI 商品套图相关能力。
- **[火山引擎](https://www.volcengine.com/)** — 字节云服务,提供视觉生成模型 API。
- **[FutureWood AI Studio](https://apify.com/futurewood)** — 基于 Apify 的电商商品图处理 API 套件，支持批量去促销贴纸水印、4K 超分白底抠图与保留原商品标签的场景图生成，按张计费，支持表格与工作流接入；仅面向静态商品图，不含模特换装与视频生成。
- **[Giky API](https://gikyapi.com/)** — 文生视频和图生视频的托管 REST API，可将商品图或文字提示转成短片预览；异步任务，预充值按量计费。
- **[Kunavo](https://kunavo.com/zh/docs/images)** — 通过付费图像编辑 API 为已有商品图更换背景，只有支持局部重绘的模型才能用蒙版指定编辑区域。
- **[MartLLM](https://martllm.com/docs/mcp)** — 托管图像、视频与音乐模型的 MCP 服务与 OpenAI 兼容接口，`studio_import_brand` 可读取商品页或店铺页，返回名称、价格、描述与最多 12 个商品的图片，用于生成品牌素材；调用前可报价并设上限拒绝超预算任务。异步任务，无免费额度，模型由第三方卖家提供。
- **[MixAI](https://imixai.xyz/)** — 可通过 OpenAI 兼容的图像生成接口为商品海报生成背景素材，接入前可在模型目录查看支持的接口和价格。生成的背景需与商品实拍图另行合成。
- **[HRES API](https://api.hresyurii.com/docs)** — 电商商品图批处理 API，提供与 remove.bg 兼容的接口（`/v1.0/removebg`）及 v2 批量接口，同一个密钥可生成纯白底图、亚马逊主图、4K 放大、商品场景图与模特试穿等；按张扣点数计费，新密钥提供测试额度。需要先有一张商品实拍图，生成的场景图与编辑结果上架前需人工核对。

## 通用生图模型

不专门面向电商,但能力上限高,适合有 Prompt 能力的团队。

- **[Midjourney](https://www.midjourney.com/)** — 审美上限高,适合概念图与营销视觉,批量与一致性较弱。
- **[Adobe Firefly](https://www.adobe.com/products/firefly.html)** — 商用授权清晰,与 Adobe 工作流打通。
- **[通义万相](https://tongyi.aliyun.com/wanxiang/)** — 阿里通义系生图模型,中文理解好。
- **[文心一格](https://yige.baidu.com/)** — 百度生图模型,中文场景适配好。
- **[Stable Diffusion](https://github.com/Stability-AI/stablediffusion)** — 开源模型,可本地部署与深度定制,需技术能力。
- **[Pixonara](https://pixonara.com)** — 浏览器端 AI 生图与生视频工具,附带可浏览的提示词库,可参考提示词写法,偏通用创作而非电商专用工作流。
- **[Clout](https://tryclout.ai/)** — 浏览器端 AI 角色、图片与视频创作套件，可用于品牌和社交内容构思；不是专用商品套图工作流。

---

## 横向对比

按典型使用场景给出选型倾向。价格与免费额度请以各产品官网为准,本表不列具体数字以免过期失效。

| 需求场景 | 首选类型 | 代表工具 |
|---|---|---|
| 白底图 → 整套商品图 | 电商专用套图工具 | PixGT、美图设计室 |
| 白底图 → 场景图 | 场景图专用工具 | PixGT、PhotoRoom、Pebblely、Flair AI |
| 服装 → AI 模特试穿 | 虚拟试穿工具 | PixGT、WeShop 唯象、Pic Copilot |
| 同款多模特 / 多姿势 | 模特替换与姿势生成 | PixGT |
| 图片 → 带货短视频 | 图生视频工具 | PixGT、即梦 AI |
| 批量处理数百 SKU | 提供 API 的方案 | Claid.ai、阿里云百炼、腾讯云 MPS |
| 单款精修 / 促销海报 | 模板型设计平台 | 稿定设计、Canva 可画 |
| 概念图 / 品牌视觉 | 通用生图模型 | Midjourney、Adobe Firefly |
| 纯抠图去背景 | 基础处理工具 | 佐糖 PicWish、remove.bg |

## 贡献

欢迎补充遗漏的工具、修正过时信息。提交前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

收录标准:产品可正常访问、面向电商或视觉生成场景、有明确的产品页面。不收录已停止服务的项目。

## 许可

本清单以 [CC BY 4.0](./LICENSE) 授权,转载或引用请注明来源。
