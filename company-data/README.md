# Company Data API（公司数据 API）

[English](#english) · [中文](#中文)

## English

This repo reads public Company Data data with Python or curl. You can read a company profile by domain, find a company's peers and competitors, and search companies with a one-sentence description. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $3.19 to $20.00 per 1,000 calls, and failed calls are not charged. All 4 capabilities: <https://everyinfra.com/en/company-data-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/company-data
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py enrich stripe.com --out company.json
python main.py peers canva.com --out peers.csv
python main.py search "payment infrastructure companies in Ireland" --out companies.csv
```

- For `enrich` and `peers`, pass a domain or website link such as stripe.com; `peers` returns up to 10 companies.
- For `search`, describe the companies in one sentence; it returns 10 per call. Narrow it with `--country`, `--employees-min` and `--employees-max`.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"company_data","action":"enrich","params":{"domain":"stripe.com"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `peers` and `search` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `enrich` | $10.40 |
| `peers` | $20.00 |
| `search` | $3.19 |

- Billing is per call, about $0.0032 to $0.0200 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `search` is billed by the rows you ask for: every 10 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

4 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Company profile | `enrich` | $10.40 |
| Peers and competitors | `peers` | $20.00 |
| Search | `search` | $3.19 |
| Brand search | `brand_search` | $0.56 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/company-data-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `enrich` (company profile)

| Field | Meaning |
|---|---|
| `name` | Company or brand name, as the dataset writes it (enrich names are often lower case). |
| `domain` | The company's main domain, such as stripe.com. |
| `description` | What the company does. |
| `industry` | Industry (enrich). |
| `company_type` | Company type (enrich), such as private or public. |
| `size` | Headcount range (enrich), such as 5001-10000. |
| `founded` | Year founded (enrich). |
| `linkedin_url` | The company's LinkedIn page (enrich). |
| `socials` | The company's social accounts (enrich), each with network (such as x, facebook or crunchbase) and url. |
| `locations` | Office locations (enrich), each with street_address, city, state, country, country_code, postal_code and primary (true for headquarters). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/company-data-api/enrich?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_fields_enrich>

#### `peers` (peers and competitors)

| Field | Meaning |
|---|---|
| `name` | Company or brand name, as the dataset writes it (enrich names are often lower case). |
| `domain` | The company's main domain, such as stripe.com. |
| `description` | What the company does. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/company-data-api/peers?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_fields_peers>

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `name` | Company or brand name, as the dataset writes it (enrich names are often lower case). |
| `domain` | The company's main domain, such as stripe.com. |
| `description` | What the company does. |
| `hq_country_code` | Headquarters country, two-letter code (search). |
| `hq_city` | Headquarters city (search). |
| `hq_street_address` | Headquarters street address (search). |
| `employee_count` | Headcount (search); absent when only a range is known. |
| `latest_round` | Most recent funding round (search): type, date and amount_usd. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `founded_year` | Year founded (search). |
| `revenue_min_usd` | Lower bound of the annual revenue estimate, US dollars (search). |
| `revenue_max_usd` | Upper bound of the annual revenue estimate, US dollars (search). |
| `funding_total_usd` | Total funding raised, US dollars (search); absent without funding records. |

All parameters and fields: <https://everyinfra.com/en/company-data-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_fields_search>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py enrich stripe.com --out company.json` | 2026-12-06 01:33 | 1 | $0.010403 |
| `python main.py peers canva.com --out peers.csv` | 2026-12-06 01:33 | 10 | $0.020000 |
| `python main.py search "payment infrastructure companies in Ireland" --out companies.csv` | 2026-12-06 01:33 | 10 | $0.003194 |

## 中文

本仓库用 Python 或 curl 读公司数据公开数据：按域名读公司画像、找同行和竞争对手，用一句话描述搜公司。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $3.19 到 $20.00，失败不收费。这个平台全部 4 个接口：<https://everyinfra.com/company-data-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/company-data
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py enrich stripe.com --out company.json
python main.py peers canva.com --out peers.csv
python main.py search "payment infrastructure companies in Ireland" --out companies.csv
```

- `enrich` 和 `peers` 传公司域名或官网链接（如 stripe.com）；`peers` 最多给 10 家。
- `search` 用一句话描述要找的公司（英文效果最好），一次给 10 家，可用 `--country`、`--employees-min`、`--employees-max` 收窄。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"company_data","action":"enrich","params":{"domain":"stripe.com"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`peers`、`search` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 公司画像 | `enrich` | $10.40 |
| 同行与竞争对手 | `peers` | $20.00 |
| 关键词搜索 | `search` | $3.19 |

- 按调用次数计费，每次约 $0.0032 到 $0.0200。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `search` 按要的条数计费，每 10 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 4 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 公司画像 | `enrich` | $10.40 |
| 同行与竞争对手 | `peers` | $20.00 |
| 关键词搜索 | `search` | $3.19 |
| 品牌检索 | `brand_search` | $0.56 |

每个接口的参数和返回字段：<https://everyinfra.com/company-data-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `enrich`（公司画像）

| 字段 | 含义 |
|---|---|
| `name` | 名称。 |
| `domain` | 公司主域名，例如 stripe.com。 |
| `description` | 简介或描述，通常比 text 短。 |
| `industry` | 行业（enrich），按原始数据原样。 |
| `company_type` | 公司类型（enrich），例如 private、public。 |
| `size` | 员工规模区间（enrich），例如 5001-10000。 |
| `founded` | 成立年份（enrich）。 |
| `linkedin_url` | 公司 LinkedIn 主页链接（enrich）。 |
| `socials` | 公司社交账号（enrich），每项有 network（如 x、facebook、crunchbase）和 url。 |
| `locations` | 公司办公地点（enrich），每项有 street_address、city、state、country、country_code、postal_code、primary（是否总部）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/company-data-api/enrich?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_fields_enrich>

#### `peers`（同行与竞争对手）

| 字段 | 含义 |
|---|---|
| `name` | 名称。 |
| `domain` | 公司主域名，例如 stripe.com。 |
| `description` | 简介或描述，通常比 text 短。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/company-data-api/peers?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_fields_peers>

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `name` | 名称。 |
| `domain` | 公司主域名，例如 stripe.com。 |
| `description` | 简介或描述，通常比 text 短。 |
| `hq_country_code` | 总部国家两位代码（search）。 |
| `hq_city` | 总部城市（search）。 |
| `hq_street_address` | 总部街道地址（search）。 |
| `employee_count` | 员工数（search）；只有区间时没有。 |
| `latest_round` | 最近一轮融资（search）：type、date、amount_usd。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `founded_year` | 成立年份（search）。 |
| `revenue_min_usd` | 年收入估计下限，美元（search）。 |
| `revenue_max_usd` | 年收入估计上限，美元（search）。 |
| `funding_total_usd` | 累计融资额，美元（search）；没有融资记录时没有。 |

完整参数和字段：<https://everyinfra.com/company-data-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_fields_search>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py enrich stripe.com --out company.json` | 2026-12-06 01:33 | 1 | $0.010403 |
| `python main.py peers canva.com --out peers.csv` | 2026-12-06 01:33 | 10 | $0.020000 |
| `python main.py search "payment infrastructure companies in Ireland" --out companies.csv` | 2026-12-06 01:33 | 10 | $0.003194 |

`enrich` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "size": "5001-10000"
}
```
