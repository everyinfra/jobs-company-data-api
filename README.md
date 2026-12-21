# Jobs and Company Data API

[English](#english) · [中文](#中文)

## English

Read public data from 7 platforms with Python or curl. Each platform has its own folder that runs on its own. You need one EveryInfra API key and no platform account or cookie.

| Platform | What the example reads | Per 1,000 calls | All endpoints |
|---|---|---|---|
| [LinkedIn](linkedin/) | Search posts by keyword, read a company page and its posts, and search jobs and read job details | $0.56 to $12.00 | [16](https://everyinfra.com/en/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_en_table) |
| [Indeed](indeed/) | Search job postings by keyword and read a company's profile, employee reviews, and salaries | $1.39 | [5](https://everyinfra.com/en/indeed-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_en_table) |
| [Glassdoor](glassdoor/) | Search companies by name and read a company's profile, employee reviews, salaries and interview reports | $1.39 | [6](https://everyinfra.com/en/glassdoor-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=glassdoor_en_table) |
| [Xing](xing/) | Search jobs by keyword and read a job's details, a company page, and a member's public profile | $1.39 | [4](https://everyinfra.com/en/xing-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_en_table) |
| [Company Data](company-data/) | Read a company profile by domain, find a company's peers and competitors, and search companies with a one-sentence description | $3.19 to $20.00 | [4](https://everyinfra.com/en/company-data-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_en_table) |
| [G2](g2/) | Search software products by keyword and read a product's profile, user reviews, and alternatives | $1.39 | [7](https://everyinfra.com/en/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_en_table) |
| [SimilarWeb](similarweb/) | Read a website's traffic overview, similar sites, and audience profile by domain | $1.39 | [3](https://everyinfra.com/en/similarweb-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_en_table) |

The last column is the number of live endpoints for that platform, 45 in total.

### Quick start

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/linkedin
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "data engineering"
```

For another platform, go to its folder. The commands are in that folder's README. Create the API key in the console: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=en_quickstart#quickstart>

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=en_mcp>

### Price

Billing is per call, with no monthly fee. Set per-key USD spend caps and RPM limits in the console. A few endpoints count "this item does not exist" as one call, and the platform's README says so. Prices: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=en_pricing>

Follow applicable law and each platform's terms when you use the data. When you use personal information such as nicknames and avatars, keep only the fields you need.

## 中文

7 个平台的公开数据，用 Python 或 curl 读。每个平台一个目录，能单独运行。只需一把 EveryInfra API Key，不用平台账号和 Cookie。

| 平台 | 示例里有什么 | 每千次 | 全部接口 |
|---|---|---|---|
| [LinkedIn](linkedin/) | 按关键词搜帖子，读公司主页和公司动态，搜职位并读职位详情 | $0.56 到 $12.00 | [16](https://everyinfra.com/linkedin-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=linkedin_zh_table) |
| [Indeed](indeed/) | 按关键词搜职位，读公司资料、员工评价和薪资 | $1.39 | [5](https://everyinfra.com/indeed-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=indeed_zh_table) |
| [Glassdoor](glassdoor/) | 按公司名搜公司，读公司资料、员工点评、薪资和面试评价 | $1.39 | [6](https://everyinfra.com/glassdoor-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=glassdoor_zh_table) |
| [Xing](xing/) | 按关键词搜职位，读职位详情、公司资料和会员公开档案 | $1.39 | [4](https://everyinfra.com/xing-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=xing_zh_table) |
| [公司数据](company-data/) | 按域名读公司画像、找同行和竞争对手，用一句话描述搜公司 | $3.19 到 $20.00 | [4](https://everyinfra.com/company-data-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=company_data_zh_table) |
| [G2](g2/) | 按关键词搜软件产品，读产品资料、用户评价和同类替代产品 | $1.39 | [7](https://everyinfra.com/g2-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=g2_zh_table) |
| [SimilarWeb](similarweb/) | 按域名读网站流量概览、相似网站和受众画像 | $1.39 | [3](https://everyinfra.com/similarweb-api?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=similarweb_zh_table) |

「全部接口」一列是这个平台在线上一共有多少个接口，这 7 个平台合计 45 个。

### 快速开始

```bash
git clone https://github.com/everyinfra/jobs-company-data-api.git
cd jobs-company-data-api/linkedin
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "data engineering"
```

换平台就进另一个目录，命令写在那个目录的 README 里。API Key 在控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=zh_quickstart#quickstart>

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=zh_mcp>

### 怎么收费

按调用次数计费，没有月费。支持在控制台设置单 Key 消费上限与 RPM 速率限制。个别接口查到「内容不存在」也算一次调用，写在那个平台的 README 里。价格见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=jobs-company-data-api&utm_content=zh_pricing>

用数据时请遵守所在地法律和平台条款，用到昵称、头像等个人信息时只留业务用得上的字段。

<!-- ecosystem-shelf -->
## Official EveryInfra Ecosystem (138 Platforms · 1,142 Structured APIs)

- **Cloud CLI** (no local Chrome/cookies): [`everyinfra/everyinfra-cli`](https://github.com/everyinfra/everyinfra-cli) (`npx @everyinfra/cli` · `uvx --from everyinfra-cli everyinfra`)
- **Dify Marketplace Official Plugin**: [EveryInfra on Dify Marketplace](https://marketplace.dify.ai/plugins/everyinfra/everyinfra)
- **n8n Verified Community Node**: [`n8n-nodes-everyinfra@0.2.3`](https://github.com/everyinfra/n8n-nodes-everyinfra)
- **Official Chrome Extension**: [EveryInfra on Chrome Web Store](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)
- **MCP Server & SDKs** (Node · Python · Go · Ruby · LangChain · CrewAI · LlamaIndex · Haystack · PydanticAI · OpenAI Agents · Vercel AI): [`everyinfra/everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins)
- **Full API Docs & Console**: [everyinfra.com/en/docs](https://everyinfra.com/en/docs?ref=d1-repo-jobsapi-b1)
<!-- /ecosystem-shelf -->

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com/en/market?ref=d1-repo-jobsapi-b1)
<!-- /company-info -->

## License

MIT
