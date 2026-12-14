# LinkedIn API

[English](#english) · [中文](#中文)

## English

This repo reads public LinkedIn data with Python or curl. You can search posts by keyword, read a company page and its posts, and search jobs and read job details. You need one EveryInfra API key and no platform account or cookie. These 5 capabilities cost $0.56 to $12.00 per 1,000 calls, and failed calls are not charged. All 16 capabilities: <https://everyinfra.com/en/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/linkedin
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "data engineering" --out posts.csv
python main.py company microsoft --out company.json
python main.py company-posts microsoft --out company_posts.csv
python main.py jobs "data engineer" --out jobs.csv
python main.py job "<job url>" --out job.json
```

- For `company` and `company-posts`, pass the short name in the company page link linkedin.com/company/<short name> (for example microsoft) or the full link. Legal company names do not work.
- For `job`, pass the `url` from a `jobs` result, for example https://www.linkedin.com/jobs/view/<number>/.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"linkedin","action":"search","params":{"keyword":"data engineering"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `company_profile`, `company_posts`, `jobs`, and `job_detail` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $12.00 |
| `company_profile` | $0.56 |
| `company_posts` | $2.32 |
| `jobs` | $0.56 |
| `job_detail` | $1.19 |

- Billing is per call, about $0.00056 to $0.0120 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 7 LinkedIn capabilities are on the platform page: <https://everyinfra.com/en/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_pricing>

### All endpoints and prices

16 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $12.00 |
| Profile search | `profile_search` | $0.56 |
| Person profile | `person_profile` | $0.78 |
| Company profile | `company_profile` | $0.56 |
| Comments | `comments` | $0.56 |
| Followers | `followers` | $0.56 |
| Jobs | `jobs` | $0.56 |
| Employees | `employees` | $0.79 |
| Company posts | `company_posts` | $2.32 |
| Person posts | `person_posts` | $4.00 |
| Job details | `job_detail` | $1.19 |
| Post details | `post_detail` | $0.79 |
| Ads | `ads` | $0.94 |
| Ad details | `ad_detail` | $0.96 |
| Company search | `company_search` | $4.00 |
| Transcript | `transcript` | $0.56 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_all>

### Fields

These are the fields that the 5 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `author_headline` | Headline of the content's author (used in posts and comments). |
| `author_url` | Profile link of the post author (search, post_detail), without tracking parameters. |
| `author_avatar_url` | Avatar link of the post author (search, post_detail). |
| `author_type` | Post author type: profile (person) or company. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Number of times the post was reshared. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `reactions` | Reaction counts by type (search): each entry has type (like, appreciation, empathy and so on) and count. |

All parameters and fields: <https://everyinfra.com/en/linkedin-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_fields_search>

#### `company_profile` (company profile)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `universal_name` | The company's short name in its LinkedIn URL. |
| `url` | Link to the record on the platform. |
| `description` | Summary or description, usually shorter than text. |
| `website` | External website entered by the account or business. |
| `industries` | Industries it belongs to. |
| `specialties` | Company specialties. |
| `employee_count` | Employee count. |
| `employee_count_range` | Employee size band as shown on LinkedIn (e.g. 10001+); steadier than the exact employee_count. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `is_verified` | Whether the platform verified the account. null means it cannot be determined. |
| `headquarters` | Headquarters location. |
| `logo_url` | Logo link. |
| `cover_url` | Company page background banner image URL. |
| `hashtags` | Hashtag list of the company page or post. |
| `job_search_url` | LinkedIn job-search URL scoped to this company. |
| `offices` | Office list: each entry carries city, state, country, street address, whether it is headquarters, and its region. |
| `headquarters_postal_code` | Postal code of the headquarters. |
| `latitude` | Latitude of the headquarters. |
| `longitude` | Longitude of the headquarters. |
| `page_type` | Page type: COMPANY, SCHOOL or SHOWCASE (showcase page). |
| `call_to_action` | The company page's call-to-action button: text (such as Visit website), url, type. |
| `similar_company_ids` | Similar companies recommended by LinkedIn (numeric IDs; can be queried again with company_profile). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/linkedin-api/company_profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_fields_company_profile>

#### `company_posts` (company posts)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `author_headline` | Headline of the content's author (used in posts and comments). |
| `author_url` | Profile link of the post author (search, post_detail), without tracking parameters. |
| `author_avatar_url` | Avatar link of the post author (search, post_detail). |
| `author_type` | Post author type: profile (person) or company. |
| `reactions` | Reaction counts by type (search): each entry has type (like, appreciation, empathy and so on) and count. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Number of times the post was reshared. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `author_id` | Numeric member ID of the post author (search). |
| `attachment` | Card attached to the post (search): type (for example job or article), title, description, subtitle, url and image_url. |
| `is_reshare` | Whether the post is a reshare of another post. |

All parameters and fields: <https://everyinfra.com/en/linkedin-api/company_posts?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_fields_company_posts>

#### `jobs` (jobs)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `company_name` | Company name. |
| `company_url` | Link to the company page. |
| `company_logo` | Company logo. |
| `location` | Location description passed through as is; the format varies by platform. |
| `salary` | Pay information. |
| `employment_type` | Employment type (full-time, part-time, contract, internship). |
| `seniority` | Seniority level. |
| `applicant_count` | Number of people who have applied to the job. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/linkedin-api/jobs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_fields_jobs>

#### `job_detail` (job details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `company_name` | Company name. |
| `company_url` | Link to the company page. |
| `company_logo` | Company logo. |
| `location` | Location description passed through as is; the format varies by platform. |
| `employment_type` | Employment type (full-time, part-time, contract, internship). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `apply_url` | Application link (job_detail): an external application page or a LinkedIn Easy Apply link. |
| `workplace_type` | Work arrangement (job_detail): onsite, remote or hybrid. |
| `is_remote` | Whether the job can be done remotely (job_detail). |
| `industries` | Industries it belongs to. |
| `salary` | Pay information. |
| `applicant_count` | Number of people who have applied to the job. |
| `benefits` | Benefits listed on the job page (job_detail); the field is absent when there are none. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `job_state` | Job status (job_detail): LISTED (open) or CLOSED. |
| `country_code` | Country code. |
| `expires_at` | Job expiry time (job_detail), ISO 8601 UTC. |
| `company_employee_count` | Employee count of the hiring company (job_detail), as counted on the LinkedIn company page. |
| `company_website` | Website of the hiring company (job_detail). |

All parameters and fields: <https://everyinfra.com/en/linkedin-api/job_detail?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_fields_job_detail>

### Tested

Before release, we ran the 5 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "data engineering" --out posts.csv` | 2026-11-25 12:15 | 10 | $0.003194 |
| `python main.py company microsoft --out company.json` | 2026-11-25 12:16 | 1 | $0.000556 |
| `python main.py company-posts microsoft --out company_posts.csv` | 2026-11-25 12:16 | 10 | $0.002319 |
| `python main.py jobs "data engineer" --out jobs.csv` | 2026-11-25 12:16 | 20 | $0.000556 |
| `python main.py job "<job url>" --out job.json` | 2026-11-25 12:17 | 1 | $0.001194 |

## 中文

本仓库用 Python 或 curl 读 LinkedIn 公开数据：按关键词搜帖子，读公司主页和公司动态，搜职位并读职位详情。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 5 个接口每千次 $0.56 到 $12.00，失败不收费。这个平台全部 16 个接口：<https://everyinfra.com/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/linkedin
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "data engineering" --out posts.csv
python main.py company microsoft --out company.json
python main.py company-posts microsoft --out company_posts.csv
python main.py jobs "data engineer" --out jobs.csv
python main.py job "<职位链接>" --out job.json
```

- `company` 和 `company-posts` 传公司主页链接 linkedin.com/company/<短名> 里的短名（如 microsoft），也可以传完整链接；不认工商注册名。
- `job` 传 `jobs` 结果里的 `url`，形如 https://www.linkedin.com/jobs/view/<数字>/。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"linkedin","action":"search","params":{"keyword":"data engineering"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`company_profile`、`company_posts`、`jobs`、`job_detail` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $12.00 |
| 公司主页 | `company_profile` | $0.56 |
| 公司动态 | `company_posts` | $2.32 |
| 职位搜索 | `jobs` | $0.56 |
| 职位详情 | `job_detail` | $1.19 |

- 按调用次数计费，每次约 $0.00056 到 $0.0120。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 16 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $12.00 |
| 账号搜索 | `profile_search` | $0.56 |
| 个人职业资料 | `person_profile` | $0.78 |
| 公司主页 | `company_profile` | $0.56 |
| 评论 | `comments` | $0.56 |
| 粉丝数量 | `followers` | $0.56 |
| 职位搜索 | `jobs` | $0.56 |
| 员工列表 | `employees` | $0.79 |
| 公司动态 | `company_posts` | $2.32 |
| 个人动态 | `person_posts` | $4.00 |
| 职位详情 | `job_detail` | $1.19 |
| 内容详情 | `post_detail` | $0.79 |
| 广告素材 | `ads` | $0.94 |
| 广告详情 | `ad_detail` | $0.96 |
| 搜公司 | `company_search` | $4.00 |
| 视频文稿 | `transcript` | $0.56 |

每个接口的参数和返回字段：<https://everyinfra.com/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_all>

### 返回字段

下面是这 5 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `author_headline` | 内容作者的 headline（帖子/评论里用）。 |
| `author_url` | 作者在原平台的主页链接。 |
| `author_avatar_url` | 帖子作者头像链接（search、post_detail）。 |
| `author_type` | 帖子作者类型：profile（个人）/ company（公司）。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 帖子被转发的次数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `reactions` | 各类反应数（search）：每项 type（like、appreciation、empathy 等）与 count。 |

完整参数和字段：<https://everyinfra.com/linkedin-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_fields_search>

#### `company_profile`（公司主页）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `universal_name` | 公司在 LinkedIn 的 URL 短名。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `website` | 账号或商家填写的外链网址。 |
| `industries` | 所属行业。 |
| `specialties` | 公司专长领域。 |
| `employee_count` | 员工数。 |
| `employee_count_range` | LinkedIn 官方展示的员工数区间（如 10001+），比 employee_count 更稳定。 |
| `follower_count` | 粉丝数。 |
| `is_verified` | 是否为平台认证账号（蓝V等）。 |
| `headquarters` | 总部所在地。 |
| `logo_url` | logo 链接。 |
| `cover_url` | 公司主页背景大图链接。 |
| `hashtags` | 公司/帖子的话题标签列表。 |
| `job_search_url` | 该公司在 LinkedIn 的招聘搜索链接。 |
| `offices` | 办公地点列表：每项含城市、州/省、国家、街道地址、是否总部与所在大区 region。 |
| `headquarters_postal_code` | 总部邮编。 |
| `latitude` | 总部纬度。 |
| `longitude` | 总部经度。 |
| `page_type` | 页面类型：COMPANY（公司）/ SCHOOL（学校）/ SHOWCASE（展示页）。 |
| `call_to_action` | 公司页的行动按钮：text（如 Visit website）、url、type。 |
| `similar_company_ids` | LinkedIn 推荐的相似公司（数字 ID，可再用 company_profile 查）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/linkedin-api/company_profile?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_fields_company_profile>

#### `company_posts`（公司动态）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `author_headline` | 内容作者的 headline（帖子/评论里用）。 |
| `author_url` | 作者在原平台的主页链接。 |
| `author_avatar_url` | 帖子作者头像链接（search、post_detail）。 |
| `author_type` | 帖子作者类型：profile（个人）/ company（公司）。 |
| `reactions` | 各类反应数（search）：每项 type（like、appreciation、empathy 等）与 count。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 帖子被转发的次数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `author_id` | 帖子作者的数字成员 ID（search）。 |
| `attachment` | 帖子附带的卡片（search）：type（如 job、article）、title、description、subtitle、url、image_url。 |
| `is_reshare` | 帖子是否为转发。 |

完整参数和字段：<https://everyinfra.com/linkedin-api/company_posts?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_fields_company_posts>

#### `jobs`（职位搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `company_name` | 公司名称。 |
| `company_url` | 公司主页链接。 |
| `company_logo` | 公司 logo。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `salary` | 薪酬信息。 |
| `employment_type` | 雇佣类型（全职/兼职/合同/实习）。 |
| `seniority` | 职级。 |
| `applicant_count` | 岗位已投递人数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/linkedin-api/jobs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_fields_jobs>

#### `job_detail`（职位详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `company_name` | 公司名称。 |
| `company_url` | 公司主页链接。 |
| `company_logo` | 公司 logo。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `employment_type` | 雇佣类型（全职/兼职/合同/实习）。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `apply_url` | 投递链接（job_detail）：站外投递页或 LinkedIn 一键投递链接。 |
| `workplace_type` | 办公方式（job_detail）：onsite 现场 / remote 远程 / hybrid 混合。 |
| `is_remote` | 是否可远程（job_detail）。 |
| `industries` | 所属行业。 |
| `salary` | 薪酬信息。 |
| `applicant_count` | 岗位已投递人数。 |
| `benefits` | 职位页列出的福利（job_detail），没有时没有这个字段。 |
| `view_count` | 浏览/播放数。 |
| `job_state` | 职位状态（job_detail）：LISTED 在招 / CLOSED 已关闭。 |
| `country_code` | 国家代码。 |
| `expires_at` | 职位到期时间（job_detail），ISO 8601 UTC。 |
| `company_employee_count` | 招聘公司的员工数（job_detail，LinkedIn 公司页口径）。 |
| `company_website` | 招聘公司官网（job_detail）。 |

完整参数和字段：<https://everyinfra.com/linkedin-api/job_detail?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_fields_job_detail>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 5 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "data engineering" --out posts.csv` | 2026-11-25 12:15 | 10 | $0.003194 |
| `python main.py company microsoft --out company.json` | 2026-11-25 12:16 | 1 | $0.000556 |
| `python main.py company-posts microsoft --out company_posts.csv` | 2026-11-25 12:16 | 10 | $0.002319 |
| `python main.py jobs "data engineer" --out jobs.csv` | 2026-11-25 12:16 | 20 | $0.000556 |
| `python main.py job "<职位链接>" --out job.json` | 2026-11-25 12:17 | 1 | $0.001194 |

`company_profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "1035",
  "description": "Every company has a mission. What's ours? To empower every p…",
  "employee_count": 230402,
  "follower_count": 29587063
}
```
