# Digital Marketing Agent

Digital Marketing Agent helps small businesses and marketing teams turn a product photo or description into social media posts. It writes platform-specific copy in English or Bengali, lets a team refine it through chat, and gives a workspace owner the final say on what goes out, where, and when.

**Supported platforms** · Facebook Pages, Instagram Professional accounts, and LinkedIn Company Pages
### Project UI
<img width="1577" height="935" alt="mar1" src="https://github.com/user-attachments/assets/6e3d36a2-4d68-4656-bdfa-065cd80d5049" />
<img width="1402" height="921" alt="mar2" src="https://github.com/user-attachments/assets/c7c1647b-8fc3-413c-85c5-52a8f6efde84" />
<img width="1427" height="884" alt="mar3" src="https://github.com/user-attachments/assets/f36e9d20-c6bb-444c-b967-f265599e0dd0" />
<img width="1412" height="912" alt="mar4" src="https://github.com/user-attachments/assets/e125e071-7bd3-4e13-ad19-cd314f6b1c02" />

## What you can do

| Screen | What it does |
| --- | --- |
| **Content Writing** | Add a product, choose platforms and languages, then generate separate captions. With live research enabled, review the sources and questions about details that still need confirmation. |
| **Product chat** | Ask for edits in plain language, such as “Make the Instagram caption shorter in English.” Each revision is saved as a separate version. |
| **Publish Scheduler** | Open **Schedule Calendar** to plan a campaign with dates, channel-specific ideas, and creative requirements. |
| **Publishing** | Review delivery jobs, check local and UTC times, and see whether each post is scheduled, published, or needs attention. |

The approval screen shows the exact copy, destination account, and delivery time. An owner can approve immediate delivery or a future schedule. If the post changes, the revised version requires its own approval.

## Quick start

**Requirements** · Docker with Compose support, plus available ports **3000** and **8000**. Open a terminal in the project folder, where [compose.yaml](compose.yaml) is located.

### 1. Create your local configuration

If you already have `.env`, edit it in place. For a fresh setup, copy the example file using the command for your operating system.

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

On macOS or Linux:

```sh
cp .env.example .env
```

Open `.env` and set the following values.

| Setting | Value for the demo |
| --- | --- |
| `DJANGO_SECRET_KEY` | A long, random secret you generate locally |
| `POSTGRES_PASSWORD` | A password you choose for the local database |
| `DEMO_USERNAME` | `demo` |
| `DEMO_PASSWORD` | A password you choose for dashboard sign-in |
| `LLM_MODE` | `mock` |
| `PRODUCT_AI_MODE` | `mock` |
| `ENABLE_REAL_PUBLISHING` | `0` |

Keep the other settings from [.env.example](.env.example) for this walkthrough. The mock demo uses fictional products and test destinations, so you can try it without API keys or social account credentials.

### 2. Start the app

```sh
docker compose up --build -d --wait
docker compose exec backend python manage.py seed_demo
```

The first build may take a few minutes. Open [the dashboard](http://localhost:3000) and sign in as **demo** with the `DEMO_PASSWORD` you set. [The API health endpoint](http://localhost:8000/health/) should return `{"status":"ok"}`.

## Try the product-to-post workflow

1. Open **Content Writing**. In **Product**, choose **New product**. Enter a name such as *Everyday Ceramic Mug* and a description such as *A 350 mL ceramic mug with a wide handle*. Click **Save product**.
2. In **Research and write**, select Facebook, Instagram, and LinkedIn. Choose English or Bengali for each platform. Enter an instruction such as “Keep the caption short and highlight how the product fits into a daily routine.” Click **Research and generate drafts**.
3. In **Drafts**, review the captions. Select the Facebook draft under **Product chat**, enter `Make the caption shorter and keep it in English.`, and click **Run product command**. Use the **Version** dropdown to compare the saved drafts.
4. With the Facebook draft selected, enter `Publish the Facebook post now.` and click **Run product command**. Under **Publishing requests**, review the exact post and the **Demo Facebook** destination, then click **Approve and publish now**.
5. Open **Publishing**. The worker should mark the job **Published** on an upcoming scheduler pass and give it a reference beginning with `mock-facebook-`. That reference is the confirmation for the demo.

To try a future delivery, select a LinkedIn draft and enter `Schedule the LinkedIn post for tomorrow at 7 PM Dhaka time.` Review the time and destination, then click **Approve and schedule**. The job appears as **Scheduled**.

Instagram captions can be drafted from a text-only brief. To deliver an Instagram image post, add a square JPEG up to 8 MB, approve its use, and generate a draft that includes it.

### Try a campaign

In **Publish Scheduler**, use **Use the seven-day Panjabi demo brief** and click **Run command**. The **Schedule Calendar** shows suggested posts by platform. Use the platform writing prompt, then open **Draft review** to compare drafts and approve versions for their demo accounts.

## Live research and publishing

- **Live research and writing** use the configured OpenAI API connection. Set `PRODUCT_AI_MODE=openai`, `OPENAI_API_KEY`, and, if needed, `OPENAI_MODEL` in `.env`. Run `docker compose up -d backend` to apply the updated environment. In live mode, the product description and optional image are sent to OpenAI. Research links and unresolved product questions appear alongside the draft.
- **Live social publishing** requires a separate non-demo workspace, an authorized destination, and its OAuth configuration. Use **Settings** to connect the destination, then enable `ENABLE_REAL_PUBLISHING=1` after configuring the backend. Real deployments also need the HTTPS callback and media settings in [.env.example](.env.example). The owner confirmation still applies.

Keep `.env` and service credentials private. Review dates, sources, product claims, and image permissions before approving a live post.

## Under the hood

The **Next.js** dashboard calls a **Django REST Framework** API. **PostgreSQL** stores products, draft versions, approvals, and scheduled jobs. **Celery Beat** checks for due jobs, and **Celery workers** process them through the **Redis** broker. Jobs are tracked independently by destination, and ambiguous provider responses are held for review.

| Resource | Where to look |
| --- | --- |
| Web dashboard | [frontend/](frontend/) |
| API, workflows, and tests | [backend/](backend/) |
| OpenAPI contract | [openapi.yaml](openapi.yaml) |
| Example catalog import | [examples/catalog.csv](examples/catalog.csv) |
| Local Windows launcher | [scripts/start_windows.py](scripts/start_windows.py) |

## Verify or troubleshoot

```sh
docker compose ps
docker compose logs --tail 100 backend worker scheduler
docker compose exec backend python manage.py test marketing
```

If sign-in fails on a new installation, confirm the seed command completed and use the demo password that was set when the account was first created. If a job remains queued, check the worker and scheduler logs. Run `docker compose down` to stop the containers while keeping the local data volumes.


