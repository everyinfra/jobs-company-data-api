# SimilarWeb API

[English](#english) · [中文](#中文)

## English

This repo reads public SimilarWeb data with Python or curl. You can read a website's traffic overview, similar sites, and audience profile by domain. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 3 capabilities: <https://everyinfra.com/en/similarweb-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/similarweb
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py traffic notion.so --out traffic.json
python main.py competitors notion.so --out competitors.csv
python main.py audience notion.so --out audience.json
```

- All three commands take a domain (for example notion.so). `traffic` maps to the `search` action, which is not a keyword search.
- The metrics are public third-party estimates, not the site's own analytics.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"similarweb","action":"search","params":{"keyword":"notion.so"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `competitors` and `audience` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `competitors` | $1.39 |
| `audience` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.

### All endpoints and prices

3 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Competitors | `competitors` | $1.39 |
| Audience | `audience` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/similarweb-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `global_rank` | Global traffic rank; a smaller number ranks higher. |
| `country_rank` | Traffic rank in its country. |
| `category_rank` | Traffic rank within its category. |
| `monthly_visits` | Monthly visits. **A SimilarWeb model estimate, not the true figure from the site owner's console.** |
| `bounce_rate` | Bounce rate: share of visits that leave after viewing one page. 0.6 means 60%. |
| `pages_per_visit` | Average number of pages viewed per visit. |
| `avg_visit_duration` | Average visit duration in hh:mm:ss (for example 00:02:30). |
| `top_countries` | Countries with the most visits, with their shares. |
| `top_keywords` | Search terms that bring the most traffic. |
| `traffic_sources` | Breakdown of traffic sources (direct / search / social / referral / email / ads) with their shares. |
| `top_referrals` | External sites that bring the most traffic. |
| `social_distribution` | Distribution of social traffic across platforms. |
| `competitors` | Competitor sites as determined by SimilarWeb. |
| `snapshot_date` | Snapshot date of this data. **Traffic data lags; do not treat it as real time.** |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/similarweb-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_fields_search>

#### `competitors` (competitors)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `relation` | Why this row is listed (competitors): similarity means SimilarWeb rates the site as similar; global_rank and country_rank mean it sits next to the queried site in the global or country traffic ranking. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `category_rank` | Traffic rank within its category. |
| `affinity` | SimilarWeb's similarity score between this site and the queried site; higher means closer (competitors). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `source_domain` | The queried site's domain; this row is one of its competitors. |
| `global_rank` | Global traffic rank; a smaller number ranks higher. |
| `country_rank` | Traffic rank in its country. |

All parameters and fields: <https://everyinfra.com/en/similarweb-api/competitors?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_fields_competitors>

#### `audience` (audience)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `male_share` | Share of male visitors. |
| `female_share` | Share of female visitors. |
| `age_distribution` | Distribution of visitors by age group. |
| `top_interested_websites` | Other sites that visitors also visit often. |
| `top_interested_topics` | Topics visitors are most interested in. |
| `top_interested_categories` | Content categories visitors are most interested in. |
| `technologies` | Technology stack used by the site. |
| `organic_traffic_share` | Share of traffic from organic search. |
| `paid_traffic_share` | Share of traffic from paid search. |
| `snapshot_date` | Snapshot date of this data. **Traffic data lags; do not treat it as real time.** |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/similarweb-api/audience?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_fields_audience>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py traffic notion.so --out traffic.json` | 2026-12-06 09:45 | 1 | $0.001389 |
| `python main.py competitors notion.so --out competitors.csv` | 2026-12-06 09:46 | 18 | $0.001389 |
| `python main.py audience notion.so --out audience.json` | 2026-12-06 09:47 | 1 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 SimilarWeb 公开数据：按域名读网站流量概览、相似网站和受众画像。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 3 个接口：<https://everyinfra.com/similarweb-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/similarweb
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py traffic notion.so --out traffic.json
python main.py competitors notion.so --out competitors.csv
python main.py audience notion.so --out audience.json
```

- 三条命令都传网站域名（如 notion.so），`traffic` 对应接口里的 `search`，但不是关键词搜索。
- 指标是第三方估算的公开数据，不等于网站自己统计工具里的实测值。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"similarweb","action":"search","params":{"keyword":"notion.so"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`competitors`、`audience` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 竞品网站 | `competitors` | $1.39 |
| 受众画像 | `audience` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 3 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 竞品网站 | `competitors` | $1.39 |
| 受众画像 | `audience` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/similarweb-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `global_rank` | 全球流量排名，数字越小越靠前。 |
| `country_rank` | 所在国家的流量排名。 |
| `category_rank` | 所属分类内的流量排名。 |
| `monthly_visits` | 月访问量。 |
| `bounce_rate` | 跳出率，只看一个页面就离开的访问占比。 |
| `pages_per_visit` | 每次访问的平均浏览页数。 |
| `avg_visit_duration` | 平均访问时长，时:分:秒（如 00:02:30）。 |
| `top_countries` | 访问量最高的国家及占比。 |
| `top_keywords` | 带来最多流量的搜索词。 |
| `traffic_sources` | 流量来源构成（直接 / 搜索 / 社交 / 外链 / 邮件 / 广告）及占比。 |
| `top_referrals` | 带来最多流量的外部站点。 |
| `social_distribution` | 社交流量在各平台间的分布。 |
| `competitors` | SimilarWeb 判定的竞品站点。 |
| `snapshot_date` | 该份数据的统计快照日期。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/similarweb-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_fields_search>

#### `competitors`（竞品网站）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `relation` | 这一行为什么列出（competitors）：similarity 是 SimilarWeb 判定的相似站，global_rank、country_rank 是全球、所在国家流量排名和查询站点相邻的站；不一定是直接竞品。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `category_rank` | 所属分类内的流量排名。 |
| `affinity` | SimilarWeb 给的这个站与查询站点的相似度得分，越大越接近（competitors）；不是已核实的受众重合率。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `source_domain` | 被查询的网站域名，这一行是它的竞争对手。 |
| `global_rank` | 全球流量排名，数字越小越靠前。 |
| `country_rank` | 所在国家的流量排名。 |

完整参数和字段：<https://everyinfra.com/similarweb-api/competitors?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_fields_competitors>

#### `audience`（受众画像）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `male_share` | 男性访客占比。 |
| `female_share` | 女性访客占比。 |
| `age_distribution` | 访客年龄段分布。 |
| `top_interested_websites` | 访客还常访问的其他站点。 |
| `top_interested_topics` | 访客最感兴趣的话题。 |
| `top_interested_categories` | 访客最感兴趣的内容分类。 |
| `technologies` | 该站使用的技术栈。 |
| `organic_traffic_share` | 自然搜索流量占比。 |
| `paid_traffic_share` | 付费搜索流量占比。 |
| `snapshot_date` | 该份数据的统计快照日期。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/similarweb-api/audience?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_fields_audience>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py traffic notion.so --out traffic.json` | 2026-12-06 09:45 | 1 | $0.001389 |
| `python main.py competitors notion.so --out competitors.csv` | 2026-12-06 09:46 | 18 | $0.001389 |
| `python main.py audience notion.so --out audience.json` | 2026-12-06 09:47 | 1 | $0.001389 |

`search` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "notion.so",
  "text": "Build Custom Agents, search across all your apps, and automa…",
  "category": "computers_electronics_and_technology/computers_electronics_and_technology"
}
```
