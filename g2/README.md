# G2 API

[English](#english) · [中文](#中文)

## English

This repo reads public G2 data with Python or curl. You can search software products by keyword and read a product's profile, user reviews, and alternatives. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 7 capabilities: <https://everyinfra.com/en/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/g2
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search slack --out products.csv
python main.py product https://www.g2.com/products/slack/reviews --out product.json
python main.py reviews https://www.g2.com/products/slack/reviews --out reviews.csv
python main.py alternatives https://www.g2.com/products/slack/reviews --out alternatives.csv
```

- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"g2","action":"search","params":{"keyword":"slack"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile`, `reviews`, and `alternatives` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `profile` | $1.39 |
| `reviews` | $1.39 |
| `alternatives` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 3 G2 capabilities are on the platform page: <https://everyinfra.com/en/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_pricing>

### All endpoints and prices

7 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| Vendor | `vendor` | $1.39 |
| Alternatives | `alternatives` | $1.39 |
| Product comparison | `compare` | $1.39 |
| Category | `category` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `product_name` | Product name. |
| `url` | Link to the record on the platform. |
| `reviews_url` | Link to the review list page. |
| `description` | Summary or description, usually shorter than text. |
| `vendor_name` | Vendor name. |
| `vendor_url` | The vendor's page on G2. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `rank` | Rank within its category. |
| `image_url` | Image link. |
| `categories` | List of categories the product belongs to. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/g2-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `slug` | URL slug of this entry. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `description` | Summary or description, usually shorter than text. |
| `url` | Link to the record on the platform. |
| `reviews_url` | Link to the review list page. |
| `alternatives_url` | Link to the alternatives comparison page. |
| `vendor_name` | Vendor name. |
| `vendor_url` | The vendor's page on G2. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `pricing_tiers` | Plan tiers and their prices. |
| `features_text` | Feature description. |
| `image_urls` | Array of image links in the platform's display order; absent when there are no images. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/g2-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_fields_profile>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `record_type` | Record type. |
| `product_slug` | URL slug of the product on G2. |
| `url` | Link to the record on the platform. |
| `aggregate_rating` | Overall rating of the product, on a 5-point scale, on the summary record (reviews). |
| `total_reviews` | Total number of reviews. |
| `top_pros` | Most mentioned pros. |
| `top_cons` | Most mentioned cons. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `id` | The record's unique ID on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `author_name` | Author's display name. |
| `author_job_title` | Job title of the reviewer. |
| `author_business_size` | Size of the reviewer's company. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `responses` | The vendor's responses to the review. |

All parameters and fields: <https://everyinfra.com/en/g2-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_fields_reviews>

#### `alternatives` (alternatives)

| Field | Meaning |
|---|---|
| `name` | Name of the object itself, for account, product and business capabilities. |
| `slug` | URL slug of this entry. |
| `url` | Link to the record on the platform. |
| `description` | Summary or description, usually shorter than text. |
| `vendor_name` | Vendor name. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `rank` | Rank within its category. |
| `source_product_slug` | Slug of the source product that started the comparison (used when looking up competitors). |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/g2-api/alternatives?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_fields_alternatives>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search slack --out products.csv` | 2026-11-29 19:28 | 10 | $0.001389 |
| `python main.py product https://www.g2.com/products/slack/reviews --out product.json` | 2026-11-29 19:28 | 1 | $0.001389 |
| `python main.py reviews https://www.g2.com/products/slack/reviews --out reviews.csv` | 2026-11-29 19:29 | 21 | $0.001389 |
| `python main.py alternatives https://www.g2.com/products/slack/reviews --out alternatives.csv` | 2026-11-29 19:29 | 10 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 G2 公开数据：按关键词搜软件产品，读产品资料、用户评价和同类替代产品。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 7 个接口：<https://everyinfra.com/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/g2
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search slack --out products.csv
python main.py product https://www.g2.com/products/slack/reviews --out product.json
python main.py reviews https://www.g2.com/products/slack/reviews --out reviews.csv
python main.py alternatives https://www.g2.com/products/slack/reviews --out alternatives.csv
```

- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"g2","action":"search","params":{"keyword":"slack"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`reviews`、`alternatives` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 同类替代产品 | `alternatives` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 7 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 厂商资料 | `vendor` | $1.39 |
| 同类替代产品 | `alternatives` | $1.39 |
| 产品对比 | `compare` | $1.39 |
| 分类列表 | `category` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `product_name` | 产品名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `reviews_url` | 评价列表页链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `vendor_name` | 厂商名称。 |
| `vendor_url` | 厂商在 G2 的主页。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `rank` | 在所属分类里的排名。 |
| `image_url` | 图片链接。 |
| `categories` | 该产品所属的分类列表。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/g2-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `slug` | 该条目的 URL 短名。 |
| `name` | 名称。 |
| `description` | 简介或描述，通常比 text 短。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `reviews_url` | 评价列表页链接。 |
| `alternatives_url` | 替代品对比页链接。 |
| `vendor_name` | 厂商名称。 |
| `vendor_url` | 厂商在 G2 的主页。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `pricing_tiers` | 各套餐档位与价格。 |
| `features_text` | 功能描述。 |
| `image_urls` | 产品截图。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/g2-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_fields_profile>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `record_type` | 记录类型。 |
| `product_slug` | 产品在 G2 的 URL 短名。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `aggregate_rating` | 产品的综合评分，5 分制，在汇总记录上（reviews）。 |
| `total_reviews` | 评价总数。 |
| `top_pros` | 被提及最多的优点。 |
| `top_cons` | 被提及最多的缺点。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `id` | 该记录在原平台上的唯一标识。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `rating` | 评分。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_job_title` | 评价人的职位。 |
| `author_business_size` | 评价人所在公司规模。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `responses` | 厂商对评价的回复。 |

完整参数和字段：<https://everyinfra.com/g2-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_fields_reviews>

#### `alternatives`（同类替代产品）

| 字段 | 含义 |
|---|---|
| `name` | 名称。 |
| `slug` | 该条目的 URL 短名。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `vendor_name` | 厂商名称。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `rank` | 在所属分类里的排名。 |
| `source_product_slug` | 发起对比的源产品 slug（查竞品时用）。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/g2-api/alternatives?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_fields_alternatives>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search slack --out products.csv` | 2026-11-29 19:28 | 10 | $0.001389 |
| `python main.py product https://www.g2.com/products/slack/reviews --out product.json` | 2026-11-29 19:28 | 1 | $0.001389 |
| `python main.py reviews https://www.g2.com/products/slack/reviews --out reviews.csv` | 2026-11-29 19:29 | 21 | $0.001389 |
| `python main.py alternatives https://www.g2.com/products/slack/reviews --out alternatives.csv` | 2026-11-29 19:29 | 10 | $0.001389 |

`profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "description": "Slack brings all your communication together in one place. I…",
  "rating": 4.5,
  "review_count": 40067,
  "rating_scale": 5
}
```
