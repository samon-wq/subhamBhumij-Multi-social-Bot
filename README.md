# SubhamBhumij-Multi-social-Bot
Don't miss out on checkout
import os
# TODO: Implement OAuth1 signed POST to https://api.twitter.com/1.1/statuses/update.json
return {"ok": False, "reason": "Implement OAuth1 request with your keys (see requests-oauthlib)"}




# ====== Utilities ======


def safe_json(resp: requests.Response) -> Dict:
try:
return resp.json()
except Exception:
return {"text": resp.text}




def fanout_post(text: str, image_url: Optional[str], platforms: List[str]) -> Dict[str, Dict]:
results = {}
for p in platforms:
p = p.lower().strip()
try:
if p == "linkedin":
results[p] = post_to_linkedin(text, image_url)
elif p == "facebook":
results[p] = post_to_facebook_page(text, image_url)
elif p == "instagram":
results[p] = post_to_instagram(text, image_url)
elif p == "x" or p == "twitter":
results[p] = post_to_x(text)
else:
results[p] = {"ok": False, "reason": "Unsupported platform"}
except Exception as e:
results[p] = {"ok": False, "reason": str(e)}
return results


# ====== FastAPI routes ======
@app.post("/chat", response_model=ChatOut)
def chat_suggest(payload: ChatIn):
s = ai_suggest(payload.text)
return {"suggestion": f"{s['caption']}\n{s['hashtags']}"}


@app.post("/post", response_model=StatusOut)
async def post(background_tasks: BackgroundTasks,
text: str = Form(...),
image_url: Optional[str] = Form(None),
platforms: str = Form("linkedin,facebook,instagram")):
"""Post now to multiple platforms. Use comma-separated platforms field."""
job_id = str(uuid.uuid4())
p_list = [p.strip() for p in platforms.split(",") if p.strip()]


def run_job():
_ = fanout_post(text, image_url, p_list)
# In a real app, persist results to DB; here we just print for logs.
print({"job_id": job_id, "results": _})


background_tasks.add_task(run_job)
return {"id": job_id, "status": "queued"}


@app.post("/post/now", response_model=Dict)
def post_now(text: str = Form(...), image_url: Optional[str] = Form(None), platforms: str = Form("linkedin,facebook,instagram")):
p_list = [p.strip() for p in platforms.split(",") if p.strip()]
return fanout_post(text, image_url, p_list)


@app.get("/")
def root():
return {"message": "Multi Social Poster Bot running. Use /post or /post/now. For hashtags, POST /chat."}
