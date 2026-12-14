# Xing API

[English](#english) · [中文](#中文)

## English

This repo reads public Xing data with Python or curl. You can search jobs by keyword and read a job's details, a company page, and a member's public profile. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 4 capabilities: <https://everyinfra.com/en/xing-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/xing
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py jobs "software engineer" --out jobs.csv
python main.py job "<job url>" --out job.json
python main.py company sap --out company.json
python main.py profile https://www.xing.com/profile/Lars_Hinrichs --out profile.json
```

- Without `--location`, `jobs` searches Berlin.
- `job` takes a /jobs/ link (the `url` from a `jobs` row) and `profile` takes a /profile/ member link; they are not interchangeable.
- For `company`, pass a short name such as sap or an xing.com/pages/ company link.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"xing","action":"jobs","params":{"keyword":"software engineer"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `job_detail`, `company`, and `profile` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `jobs` | $1.39 |
| `job_detail` | $1.39 |
| `company` | $1.39 |
| `profile` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `jobs` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

4 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Jobs | `jobs` | $1.39 |
| Job details | `job_detail` | $1.39 |
| Company | `company` | $1.39 |
| Details | `profile` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/xing-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `jobs` (jobs)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `company` | Company name. |
| `location` | Location description passed through as is; the format varies by platform. |
| `salary_min` | Lower end of the salary range. |
| `salary_max` | Upper end of the salary range. |
| `salary_median` | Median salary. |
| `salary_currency` | Salary currency. |
| `employment_type` | Employment type (full-time, part-time, contract). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/xing-api/jobs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_fields_jobs>

#### `job_detail` (job details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `company` | Company name. |
| `company_url` | Link to the company page. |
| `location` | Location description passed through as is; the format varies by platform. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `salary_min` | Lower end of the salary range. |
| `salary_max` | Upper end of the salary range. |
| `salary_median` | Median salary. |
| `salary_currency` | Salary currency. |
| `employment_type` | Employment type (full-time, part-time, contract). |
| `career_level` | Career level (intern, professional, management, and so on). |
| `discipline` | Professional field category, from Xing's job function system for German-speaking markets. |
| `industry` | Industry. |
| `remote_option` | Remote work option. |
| `company_size` | Company size range. |
| `apply_url` | Application link. |
| `valid_through` | Date until which the job posting is valid. |
| `keywords` | Keyword tags. |
| `language` | Content language code (for example zh, en) as judged by the platform; it can be wrong. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `description` | Summary or description, usually shorter than text. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/xing-api/job_detail?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_fields_job_detail>

#### `company` (company)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `summary` | Personal summary. |
| `description` | Summary or description, usually shorter than text. |
| `industry` | Industry. |
| `website` | External website entered by the account or business. |
| `founded_year` | Year the company was founded. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `employee_count` | Number of employees. |
| `company_size` | Company size range. |
| `locations` | List of work locations. |
| `logo_url` | Company logo. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/xing-api/company?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_fields_company>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `username` | Username (@handle). |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `headline` | One-line title. |
| `location` | Location description passed through as is; the format varies by platform. |
| `city` | City name in the platform's language, not normalized. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `current_company` | Company the person currently works at. |
| `current_title` | Current job title. |
| `is_premium` | Whether the user is a paid Xing member. |
| `avatar_url` | Avatar image link. |
| `skills` | Skill tags. |
| `languages` | Languages the person speaks. |
| `interests` | Interest tags. |
| `timeline` | Career history timeline. |
| `url` | Link to the record on the platform. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/xing-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_fields_profile>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py jobs "software engineer" --out jobs.csv` | 2026-12-06 01:29 | 20 | $0.001389 |
| `python main.py job "<job url>" --out job.json` | 2026-12-06 01:29 | 1 | $0.001389 |
| `python main.py company sap --out company.json` | 2026-12-06 01:29 | 1 | $0.001389 |
| `python main.py profile https://www.xing.com/profile/Lars_Hinrichs --out profile.json` | 2026-12-06 01:30 | 1 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Xing 公开数据：按关键词搜职位，读职位详情、公司资料和会员公开档案。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 4 个接口：<https://everyinfra.com/xing-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/xing
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py jobs "software engineer" --out jobs.csv
python main.py job "<职位链接>" --out job.json
python main.py company sap --out company.json
python main.py profile https://www.xing.com/profile/Lars_Hinrichs --out profile.json
```

- `jobs` 不加 `--location` 时在 Berlin 搜。
- `job` 传 /jobs/ 职位链接（用 `jobs` 结果里的 `url`），`profile` 传 /profile/ 会员档案链接，两种不能混用。
- `company` 传公司短名（如 sap）或 xing.com/pages/ 公司链接。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"xing","action":"jobs","params":{"keyword":"software engineer"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`job_detail`、`company`、`profile` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 职位搜索 | `jobs` | $1.39 |
| 职位详情 | `job_detail` | $1.39 |
| 公司资料 | `company` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `jobs` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 4 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 职位搜索 | `jobs` | $1.39 |
| 职位详情 | `job_detail` | $1.39 |
| 公司资料 | `company` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/xing-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `jobs`（职位搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `company` | 公司名称。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `salary_min` | 薪酬区间下限。 |
| `salary_max` | 薪酬区间上限。 |
| `salary_median` | 薪酬中位数。 |
| `salary_currency` | 薪酬币种。 |
| `employment_type` | 雇佣类型（全职/兼职/合同工）。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/xing-api/jobs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_fields_jobs>

#### `job_detail`（职位详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `company` | 公司名称。 |
| `company_url` | 公司主页链接。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `country` | 国家或地区。 |
| `salary_min` | 薪酬区间下限。 |
| `salary_max` | 薪酬区间上限。 |
| `salary_median` | 薪酬中位数。 |
| `salary_currency` | 薪酬币种。 |
| `employment_type` | 雇佣类型（全职/兼职/合同工）。 |
| `career_level` | 职业层级（实习/专业人员/管理层等）。 |
| `discipline` | 专业领域分类，Xing 的德语区职能体系。 |
| `industry` | 所属行业。 |
| `remote_option` | 远程办公选项。 |
| `company_size` | 公司规模区间。 |
| `apply_url` | 投递链接。 |
| `valid_through` | 岗位有效期截止日。 |
| `keywords` | 关键词标签。 |
| `language` | 内容语言代码（如 zh、en），由平台判定，可能不准。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `description` | 简介或描述，通常比 text 短。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/xing-api/job_detail?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_fields_job_detail>

#### `company`（公司资料）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `summary` | 个人简介。 |
| `description` | 简介或描述，通常比 text 短。 |
| `industry` | 所属行业。 |
| `website` | 账号或商家填写的外链网址。 |
| `founded_year` | 公司成立年份。 |
| `follower_count` | 粉丝数。 |
| `employee_count` | 员工数。 |
| `company_size` | 公司规模区间。 |
| `locations` | 工作地点列表。 |
| `logo_url` | 公司 logo。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/xing-api/company?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_fields_company>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `username` | 用户名（@handle）。 |
| `name` | 名称。 |
| `headline` | 一句话头衔：profile 是个人当前职位或职业头衔，company 是公司主页上的标语。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `country` | 国家或地区。 |
| `current_company` | 当前所在公司。 |
| `current_title` | 当前职位名称。 |
| `is_premium` | 是否为 Xing 付费会员。 |
| `avatar_url` | 头像图片链接。 |
| `skills` | 技能标签。 |
| `languages` | 掌握的语言。 |
| `interests` | 兴趣标签。 |
| `timeline` | 职业经历时间线。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/xing-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_fields_profile>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py jobs "software engineer" --out jobs.csv` | 2026-12-06 01:29 | 20 | $0.001389 |
| `python main.py job "<职位链接>" --out job.json` | 2026-12-06 01:29 | 1 | $0.001389 |
| `python main.py company sap --out company.json` | 2026-12-06 01:29 | 1 | $0.001389 |
| `python main.py profile https://www.xing.com/profile/Lars_Hinrichs --out profile.json` | 2026-12-06 01:30 | 1 | $0.001389 |

`job_detail` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "159150774.cf1102",
  "title": "Senior Solution Engineer (m/w/d)",
  "language": "de",
  "posted_at": "2026-11-12T17:03:22+00:00"
}
```
