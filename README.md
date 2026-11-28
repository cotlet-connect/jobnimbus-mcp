# JobNimbus API integration and MCP server: connect JobNimbus to ChatGPT, Claude and any AI agent

**JobNimbus API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your JobNimbus account.** JobNimbus has an open API, Zapier and Make, but no official MCP server and no ChatGPT or Claude app; the MCP servers for it come from third parties and run on an API key you create. Cotlet.dev connects your own signed-in JobNimbus account to any AI agent, so you ask in plain words and the AI follows up estimates, moves jobs and chases invoices for you.

## What you can ask

> List JobNimbus estimates with no answer after 5 days and draft a follow-up for each.

> Find customers whose job closed over a year ago and draft a check-in text for each.

> Add up material invoices for the Miller job and show my profit against the contract.

> Which jobs have sat in one board status for over 10 days?

> How many jobs did each rep sell this week, and what is the total value?

## What contractors ask their AI to do in JobNimbus

From contractors' posts on Reddit, Facebook groups, review sites and the JobNimbus help center (checked 25 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Follow up estimates | "List estimates sent over 5 days ago with no answer and draft a follow-up for each. Send after my OK." | Weekly |
| Past customer follow-ups | "Find customers whose job closed over a year ago and draft a check-in text for each." | Monthly |
| Job profit from supplier invoices | "Add up material invoices for the Miller job and show my profit against the contract." | When a job closes |
| Unstick the board | "Which jobs have sat in one board status for over 10 days? List the owner and next step." | Weekly |
| Add a lead from a call | "Create a contact and job from these call notes and put it in Lead." | When a call comes in |
| Weekly sales numbers | "How many jobs were sold this week, by rep, and what is the total value?" | Weekly |

Your AI asks you before it sends, buys, replies or changes anything. Payments stay in your hands.

## JobNimbus API

JobNimbus has its own open API: you create a key in Settings > API, and the endpoints are in the [JobNimbus Public API docs](https://documenter.getpostman.com/view/3919598/S11PpG4x).

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its JobNimbus tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"jobnimbus":{"command":"uvx","args":["jobnimbus-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t jobnimbus-mcp .
docker run -i --rm -e COTLET_API_KEY jobnimbus-mcp
```

Tools: `jobnimbus_guide`, `jobnimbus_status`, `jobnimbus_open`, `jobnimbus_read`, `jobnimbus_click`, `jobnimbus_type`, `jobnimbus_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install jobnimbus-mcp        # or run it once: uvx jobnimbus-mcp connect
jobnimbus-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 jobnimbus_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 jobnimbus_agent.py status    # is JobNimbus ready in your Cotlet.dev account
python3 jobnimbus_agent.py guide     # JobNimbus screens and sign-in link
python3 jobnimbus_agent.py read      # open JobNimbus, read the page, close the browser
python3 jobnimbus_agent.py tools     # list Cotlet.dev tools
python3 jobnimbus_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in JobNimbus

These are real jobs JobNimbus users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in JobNimbus account.

### Estimates and past customers

#### Can ChatGPT or Claude follow up my unanswered estimates in JobNimbus?

Yes. With Cotlet, ChatGPT or Claude lists the estimates in your signed-in JobNimbus account that were sent more than 5 days ago with no answer, and drafts a follow-up for each customer. Nothing is sent until you say yes.

Ask your agent: "List JobNimbus estimates sent over 5 days ago with no answer and draft a follow-up for each customer. Send nothing until I say so."

As an API endpoint: Yes. Save the unanswered-estimate list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI run follow-ups for my past JobNimbus customers?

Yes. With Cotlet, your agent finds customers in JobNimbus whose job closed more than a year ago, drafts a short check-in text or email for each and sends it after your OK. Nothing is sent until you say yes.

Ask your agent: "Find JobNimbus customers whose job closed over a year ago and draft a short check-in message for each. Show me the list before sending."

As an API endpoint: Yes. Save the past-customer list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

### Jobs and profit

#### Can AI track job profit in JobNimbus from my supplier invoices?

Yes. JobNimbus has a Profit Tracker tab on each job for estimates, material orders and work orders. With Cotlet, your agent also reads supplier invoices you upload, adds up the materials and shows your profit against the contract.

Ask your agent: "Add up the material invoices for the Miller job in JobNimbus and show my profit against the contract."

As an API endpoint: Yes. Save the profit check as an endpoint in Cotlet and call it from n8n, Make or Zapier when a job closes.

#### Can ChatGPT or Claude show me which jobs are stuck on my JobNimbus board?

Yes. With Cotlet, your agent reads the Jobs board in your signed-in JobNimbus account, lists jobs that have sat in one status for more than 10 days and names the sales rep and a next step for each.

Ask your agent: "Which JobNimbus jobs have sat in one board status for over 10 days? List the owner and a next step for each."

As an API endpoint: Yes. Save the stuck-jobs list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to email your reps.

### Leads and sales numbers

#### Can ChatGPT or Claude add a lead from a phone call in JobNimbus?

Yes. With Cotlet, your agent takes your call notes, creates the contact in your signed-in JobNimbus account, adds a job with them and puts it in the Lead status. Nothing is created until you say yes.

Ask your agent: "Create a JobNimbus contact and job from these call notes and put the job in Lead. Show me the details before saving."

As an API endpoint: Yes. Save the lead step as an endpoint in Cotlet and call it from n8n, Make or Zapier whenever a call comes in.

#### Can ChatGPT or Claude give me my weekly sales numbers from JobNimbus?

Yes. With Cotlet, your agent reads the Sold column of your JobNimbus board and counts the jobs sold this week, by sales rep, with the total value. It is a read only report, so nothing changes in JobNimbus.

Ask your agent: "How many JobNimbus jobs were sold this week, by sales rep, and what is the total value?"

As an API endpoint: Yes. Save the weekly numbers as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to post them to your team.

## Questions from JobNimbus users

**Does JobNimbus have an API?**

Yes. JobNimbus has an open API: any user with Settings access creates a key in Settings > API, and the pricing page lists API and webhooks on all four plans (checked 25 Nov 2026). Building on it means writing code. Cotlet.dev works in your own JobNimbus account, with no key to create or renew.

**Is there an official JobNimbus MCP server?**

No official one. JobNimbus publishes no MCP server and no ChatGPT or Claude app (checked 25 Nov 2026). Third-party servers such as Composio run on a JobNimbus API key. Cotlet.dev is a hosted MCP server that works in your signed-in JobNimbus account with Claude, ChatGPT, Cursor, Codex and n8n.

**How do I connect JobNimbus to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to JobNimbus once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no JobNimbus API key.

**Can Claude move jobs on my JobNimbus board?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude shows each move on the board and waits for your OK.

**Can AI track job profit in JobNimbus?**

Yes. Your AI reads the job, its estimate and the material invoices you attached and shows cost against the contract. It can also read supplier invoices you upload.

**Can AI run follow-ups for past JobNimbus customers?**

It finds customers by closed date, drafts a check-in for each and sends them after your OK. For a schedule, use the JobNimbus API or Zapier, or set it up as a Cotlet.dev automation.

## Find it on

- [JobNimbus on Cotlet.dev](https://cotlet.dev/integrations/mcp/jobnimbus?utm_source=github&utm_medium=readme&utm_campaign=jobnimbus&utm_content=find)
- [PyPI package jobnimbus-mcp](https://pypi.org/project/jobnimbus-mcp/)
- [Odel](https://odel.app/modules/cotlet/jobnimbus)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/jobnimbus/)
- [Step-by-step guide (PDF) on Internet Archive](https://archive.org/details/cotlet-connect-jobnimbus-to-ai-agents-guide)

## Also works with

- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/jobnimbus?utm_source=github&utm_medium=readme&utm_campaign=jobnimbus

Start free: https://cotlet.dev/signup?app=jobnimbus&utm_source=github&utm_medium=readme&utm_campaign=jobnimbus
