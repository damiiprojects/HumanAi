# HumanAi

Auto-managed storage for the Humanlike Scratch Model training scripts: model checkpoints live as GitHub Release assets, the subtitle corpus lives under data/subtitles/.

# Host inference server

A small FastAPI service that loads the trained "Host" model once and serves
chat replies over HTTP. This is the thing your Godot web export talks to —
the game itself never downloads or runs the model.

## Why this shape

- `model.pt` is ~229MB — too big to ship to every player's browser.
- The model is a hand-rolled PyTorch architecture, not something that runs
  inside a WASM web export without a lot of extra porting work.
- This decouples training from the game: retrain, redeploy this folder,
  done. The Godot project never needs to change or be rebuilt when the
  model improves. That's what "connect to the repo" actually looks like in
  practice — you don't talk to GitHub at runtime from the game, you talk to
  this always-on service, which happens to pull its weights from GitHub
  once, at its own startup.
- Inference on a model this size is fast enough on plain CPU — no GPU
  needed for serving, only for training.

## Deploy on Render

1. Push this `inference_server/` folder to a repo Render can see (can be a
   folder inside your Godot game's repo, or its own small repo — either
   works, Render just needs a path to build from).
2. On Render: **New → Web Service** → connect that repo → set **Root
   Directory** to `inference_server` (if it's a subfolder).
3. Build command: `pip install -r requirements.txt`
4. Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
5. Leave `GITHUB_TOKEN` unset — the HumanAi repo is public, so pulling
   `model.pt` at startup doesn't need auth. Only add a `GITHUB_TOKEN` env
   var later if you ever hit GitHub's 60-requests/hour unauthenticated
   limit (unlikely — this only fetches once per deploy/restart).
6. Deploy. Render gives you a permanent HTTPS URL, e.g.
   `https://host-ai.onrender.com` — that's what the game calls.
7. Test it: `curl https://host-ai.onrender.com/health` should return
   `{"status":"ok","device":"cpu","model_loaded":true}`.

**To pick up new training progress later:** just trigger a redeploy on
Render (manual deploy button, or push any commit). It re-pulls whatever is
currently live on the `scratch-model-checkpoint` release. Nothing in Godot
needs to change.

## API

`POST /chat`

```json
{
  "history": [
    {"speaker": "Dami", "text": "wya"},
    {"speaker": "Host", "text": "otw, 5 mins"},
    {"speaker": "Dami", "text": "i just failed my test"}
  ],
  "host_name": "Host"
}
```

Response:

```json
{"reply": "omg sorry, which paper was it"}
```

Only send the last several turns (the server trims to the last 8 anyway) —
no need to send the whole game's chat log every time.

## Calling it from Godot (web export)

Use an `HTTPRequest` node. Two things matter for the web export specifically:

- **Must be HTTPS.** Your game page (GitHub Pages, itch.io, etc.) is served
  over HTTPS, and browsers block an HTTPS page from calling a plain HTTP
  endpoint ("mixed content"). Render's URL is HTTPS by default, so this is
  already satisfied — just don't swap in an `http://` URL for local testing
  and forget to swap it back.
- **CORS** is already enabled server-side (`allow_origins=["*"]` in
  `app.py`) so the browser will allow the cross-origin call. Once your
  game's final URL is fixed, tighten that to your actual domain instead of
  `"*"`.

```gdscript
extends Node

const HOST_API_URL := "https://host-ai.onrender.com/chat"

var _http := HTTPRequest.new()

func _ready() -> void:
	add_child(_http)
	_http.request_completed.connect(_on_host_reply)

func ask_host(history: Array, player_name: String) -> void:
	# history: Array of {"speaker": String, "text": String}, oldest first
	var body := JSON.stringify({
		"history": history,
		"host_name": "Host",
	})
	var headers := ["Content-Type: application/json"]
	_http.request(HOST_API_URL, headers, HTTPClient.METHOD_POST, body)

func _on_host_reply(result: int, response_code: int, headers: PackedStringArray, body: PackedByteArray) -> void:
	if response_code != 200:
		push_warning("Host API error: %d" % response_code)
		return
	var data = JSON.parse_string(body.get_string_from_utf8())
	var reply: String = data.get("reply", "")
	# hand `reply` to whatever displays the Host's line in your game UI
```

## A note on cold starts

Render's free tier spins a service down after inactivity and takes ~30-60s
to wake back up on the next request. If that matters for your Jan 1
release, either use a paid "always on" instance, or have the game fire a
throwaway `GET /health` call as soon as the game loads (before the player
reaches the AI part), so the server is already warm by the time it's
actually needed.
