# Indeed API

[English](#english) · [中文](#中文)

## English

This repo reads public Indeed data with Python or curl. You can search job postings by keyword and read a company's profile, employee reviews, and salaries. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 5 capabilities: <https://everyinfra.com/en/indeed-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/indeed
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py jobs "python developer" --out jobs.csv
python main.py company https://www.indeed.com/cmp/Microsoft
python main.py reviews Microsoft --out reviews.csv
python main.py salaries Microsoft --out salaries.csv
```

- For `company`, pass a /cmp/<company> link. For `reviews` and `salaries`, pass the company's short name (for example Microsoft) or a /cmp/<company>/ link. Spaces become hyphens; it is not a fuzzy search.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"indeed","action":"search","params":{"keyword":"python developer"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile`, `company_reviews`, and `salaries` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `profile` | $1.39 |
| `company_reviews` | $1.39 |
| `salaries` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.

### All endpoints and prices

5 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Company reviews | `company_reviews` | $1.39 |
| Salaries | `salaries` | $1.39 |
| Interviews | `interviews` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/indeed-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `company` | Company name. |
| `company_url` | The company's page on Indeed. |
| `location` | Location description passed through as is; the format varies by platform. |
| `salary` | Salary, exactly as shown on the posting (may be range text rather than a number). |
| `job_type` | Employment type (full-time / part-time / contract). |
| `company_rating` | Company rating, on a 5-point scale. |
| `company_review_count` | Number of reviews the company has received. |
| `apply_url` | Application link. |
| `is_expired` | Whether the job has been taken down. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/indeed-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `website` | External website entered by the account or business. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `image_url` | Image link. |
| `size_min` | Lower bound of company size (employee count). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/indeed-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_fields_profile>

#### `company_reviews` (company reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_compensation` | Compensation and benefits rating, on a 5-point scale. |
| `rating_culture` | Company culture rating, on a 5-point scale. |
| `rating_job_security` | Job security rating, on a 5-point scale. |
| `rating_management` | Management rating, on a 5-point scale. |
| `job_title` | Job title. |
| `location` | Location description passed through as is; the format varies by platform. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `is_current_employee` | Whether the reviewer is a current employee (false = former employee). |
| `helpful_count` | Number of times this review was marked "helpful". |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/indeed-api/company_reviews?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_fields_company_reviews>

#### `salaries` (salaries)

| Field | Meaning |
|---|---|
| `job_title` | Job title. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `salary` | Salary, exactly as shown on the posting (may be range text rather than a number). |
| `salary_type` | Salary period (year / month / hour). **Comparing numbers without checking it can be off by an order of magnitude.** |
| `reported_count` | Number of people who reported this item. |
| `company_name` | Company name. |
| `company_salary_count` | Number of samples in the company's salary data. |
| `updated_at` | Time the information was updated. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/indeed-api/salaries?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_fields_salaries>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py jobs "python developer" --out jobs.csv` | 2026-11-29 18:59 | 15 | $0.001389 |
| `python main.py company https://www.indeed.com/cmp/Microsoft` | 2026-11-29 19:31 | 1 | $0.001389 |
| `python main.py reviews Microsoft --out reviews.csv` | 2026-11-29 18:59 | 20 | $0.001389 |
| `python main.py salaries Microsoft --out salaries.csv` | 2026-11-29 18:59 | 17 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Indeed 公开数据：按关键词搜职位，读公司资料、员工评价和薪资。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 5 个接口：<https://everyinfra.com/indeed-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/indeed
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py jobs "python developer" --out jobs.csv
python main.py company https://www.indeed.com/cmp/Microsoft
python main.py reviews Microsoft --out reviews.csv
python main.py salaries Microsoft --out salaries.csv
```

- `company` 传 /cmp/<公司> 链接；`reviews`、`salaries` 传公司短名（如 Microsoft）或 /cmp/<公司>/ 链接，公司名里的空格会换成连字符，不做模糊搜索。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"indeed","action":"search","params":{"keyword":"python developer"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`company_reviews`、`salaries` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 公司评价 | `company_reviews` | $1.39 |
| 薪资 | `salaries` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 5 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 公司评价 | `company_reviews` | $1.39 |
| 薪资 | `salaries` | $1.39 |
| 面试评价 | `interviews` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/indeed-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `company` | 公司名称。 |
| `company_url` | 公司在 Indeed 的页面。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `salary` | 薪酬，原文透传（可能是区间文本而非数值）。 |
| `job_type` | 雇佣类型（全职/兼职/合同工）。 |
| `company_rating` | 公司评分，5 分制。 |
| `company_review_count` | 公司收到的评价数。 |
| `apply_url` | 投递链接。 |
| `is_expired` | 岗位是否已下线。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/indeed-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `website` | 账号或商家填写的外链网址。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `image_url` | 图片链接。 |
| `size_min` | 公司规模下限（员工数）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/indeed-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_fields_profile>

#### `company_reviews`（公司评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `rating` | 评分。 |
| `rating_compensation` | 薪酬福利评分，5 分制。 |
| `rating_culture` | 企业文化评分，5 分制。 |
| `rating_job_security` | 工作稳定性评分，5 分制。 |
| `rating_management` | 管理层评分，5 分制。 |
| `job_title` | 职位名称。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `country` | 国家或地区。 |
| `is_current_employee` | 评价人是否在职（false = 前员工）。 |
| `helpful_count` | 该评价被标为「有帮助」的次数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/indeed-api/company_reviews?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_fields_company_reviews>

#### `salaries`（薪资）

| 字段 | 含义 |
|---|---|
| `job_title` | 职位名称。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `salary` | 薪酬，原文透传（可能是区间文本而非数值）。 |
| `salary_type` | 薪酬周期（年/月/时）。 |
| `reported_count` | 报告该项的人数。 |
| `company_name` | 公司名称。 |
| `company_salary_count` | 公司薪酬数据的样本数。 |
| `updated_at` | 信息更新时间。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/indeed-api/salaries?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_fields_salaries>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py jobs "python developer" --out jobs.csv` | 2026-11-29 18:59 | 15 | $0.001389 |
| `python main.py company https://www.indeed.com/cmp/Microsoft` | 2026-11-29 19:31 | 1 | $0.001389 |
| `python main.py reviews Microsoft --out reviews.csv` | 2026-11-29 18:59 | 20 | $0.001389 |
| `python main.py salaries Microsoft --out salaries.csv` | 2026-11-29 18:59 | 17 | $0.001389 |

`company_reviews` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "69ec061ce9aa3d3a",
  "rating": "5",
  "helpful_count": "0",
  "posted_at": "2026-11-25T00:00:00+00:00",
  "rating_scale": "5"
}
```
