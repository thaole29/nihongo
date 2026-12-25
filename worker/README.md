# Nihongo chat proxy (Cloudflare Worker)

Cầu nối giữa app và **NVIDIA NIM API**. Nhờ nó, người vào
https://thaole29.github.io/nihongo/ chat được ngay mà **không phải tự đăng ký API key**.

Vì sao phải có worker:
- NVIDIA chặn CORS → trình duyệt không gọi thẳng được.
- API key không thể nhét vào `index.html` (repo public, GitHub Pages → lộ key).

## Chi phí: 0đ

| | Free tier | Cần thẻ? |
|---|---|---|
| Cloudflare Workers | 100.000 request/ngày, không hết hạn | Không |
| Tên miền | `ten-cua-ban.workers.dev` cho sẵn | Không |
| NVIDIA build.nvidia.com | ~1.000 credit dùng thử, ~40 request/phút | Không |

Vượt 100k request/ngày mới phải lên gói $5/tháng — app cá nhân không chạm tới.
Cái hết trước là **credit NVIDIA**, không phải hạn mức Cloudflare.

## Deploy (5 phút)

```bash
# 1. Lấy API key NVIDIA
#    https://build.nvidia.com → đăng nhập → chọn model bất kỳ → "Get API Key"
#    Key có dạng nvapi-xxxxx

# 2. Cài wrangler + đăng nhập Cloudflare (mở trình duyệt 1 lần)
npm install -g wrangler
wrangler login

# 3. Nạp key vào secret (KHÔNG bao giờ nằm trong git)
cd worker
wrangler secret put NVIDIA_API_KEY      # dán nvapi-... rồi Enter

# 4. Deploy
wrangler deploy
```

Wrangler in ra URL kiểu `https://nihongo-chat.<tên-bạn>.workers.dev`. Kiểm tra:

```bash
curl https://nihongo-chat.<tên-bạn>.workers.dev/
# {"ok":true,"service":"nihongo-chat-proxy"}
```

## Nối vào app

Mở `index.html`, tìm hằng số gần đầu phần chat rồi dán URL vào:

```js
const CHAT_WORKER_URL = 'https://nihongo-chat.<tên-bạn>.workers.dev';
```

URL worker **không phải bí mật** — cứ commit lên GitHub. Key nằm trong secret của
Cloudflare, không đi kèm URL.

Xong: mọi người mở app → ⚙️ Cài đặt AI → chọn **NVIDIA (qua server riêng)** là chat được.
Không dán URL vào `index.html` thì vẫn tự dán tay trong ⚙️ Cài đặt AI (lưu localStorage).

## Chống xài chùa

URL worker public, ai biết cũng gọi được. Ba lớp chặn đã có sẵn trong code:

1. **Origin whitelist** — chỉ `thaole29.github.io` + localhost. Trang lạ nhúng app sẽ bị 403.
   Đổi danh sách ở `ALLOWED_ORIGINS` trong `wrangler.toml`.
2. **Prompt cứng server-side** — worker chỉ biết làm một việc: tán gẫu tiếng Nhật + bắt lỗi.
   Client không gửi system prompt lên, nên lấy được URL cũng không biến nó thành ChatGPT free được.
3. **Rate limit theo IP** — 12 request/phút, 120/giờ (`LIMITS` trong `nihongo-worker.js`).

Lớp 3 đếm trong RAM của isolate nên chỉ là *best effort* — Cloudflare tái tạo isolate thì
bộ đếm reset. Muốn trần cứng thì thêm rule ở dashboard (gói Free được 1 rule):

> Cloudflare dashboard → Workers & Pages → chọn worker → **Settings → Rate limiting**
> hoặc Security → WAF → Rate limiting rules → ví dụ 30 request / 1 phút / IP.

Nếu thấy credit tụt bất thường: `wrangler tail` để xem log realtime, hoặc rotate key
(`wrangler secret put NVIDIA_API_KEY` lần nữa với key mới).

## Đổi model

App tự hỏi worker `GET /models` để đổ dropdown, nên **không cần sửa code khi NVIDIA thêm/bỏ model**.
Muốn đổi model mặc định thì sửa `DEFAULT_MODEL` trong `wrangler.toml` rồi `wrangler deploy`.

### Model chết thì worker tự đổi (không bắt người dùng chọn tay)

Model NIM có **vòng đời**: NVIDIA công bố ngày EOL rồi gỡ hẳn, không báo trước cho app.
Chuyện đã xảy ra thật: `openai/gpt-oss-120b` EOL ngày **03/09/2026**, và từ hôm đó mọi
request trả `400 … has reached its end of life` — cả tab Trò chuyện lẫn ❓ Hỏi nhanh chết
cứng, dù danh sách `/models` vẫn còn cả chục model dùng được.

Chỉ đổi `DEFAULT_MODEL` là vá cho lần này thôi; lần sau model mới EOL thì lại chết y hệt.
Nên worker có **hàng dự phòng** (`FALLBACK_MODELS` trong `wrangler.toml`):

- Model chết (404, `end of life`, `suspended`, `retired`…) hoặc **quá tải**
  (`ResourceExhausted`) → worker lặng lẽ gọi lại bằng model kế trong hàng rồi trả lời
  như thường, kèm `swapped:true` để client cập nhật dropdown.
- Cả hai ca này NVIDIA đều trả lỗi **ngay** (không tốn lượt inference), nên đổi model chỉ
  tốn thêm vài trăm ms — người học không thấy gì.
- Lỗi **không** đổi model: sai API key, hết credit (429), model trả JSON hỏng. Ba ca này
  đổi model cũng vô ích, dừng luôn cho nhanh.
- `GET /models` cũng trả `default` là model **còn sống** đầu tiên (+ `fallbacks[]`).
  Trước đây nó trả thẳng `DEFAULT_MODEL`; khi hằng số đó chết thì client tụt xuống
  `list[0]` — mà danh sách xếp theo abc nên `list[0]` là `01-ai/yi-large`, model chưa hề
  được đo cho việc bắt lỗi tiếng Nhật.

### Model treo cũng phải đổi (08/09/2026)

Sáng 08/09 ❓ Hỏi nhanh báo lỗi NVIDIA. Lần này model không chết — nó **treo**.
Đo cùng câu こんにちは qua gpt-oss-20b: 7s / 14s / 77s / quá 120s không trả lời.

Ba lỗ hổng trong bản 05/09, cùng một gốc: model không trả lời được thì phải đổi
model, nhưng mới áp cho model *chết* và *quá tải*:

- `fetch` trong Workers **không có timeout mặc định** → NVIDIA treo thì worker
  treo theo cho tới lúc trình duyệt bỏ cuộc. Nay mỗi lượt có `AbortController`.
- fetch ném lỗi (đứt kết nối) bị coi là `hard` → dừng luôn, không đụng tới hàng
  dự phòng. Nay là ca đáng đổi model nhất.
- 5xx cũng dừng luôn, dù 5xx là lỗi của **riêng model đó** (đo được:
  mistral-nemotron 500, gemma-4 lỗi inference, model khác vẫn chạy).

Và một cái bẫy chỉ lộ ra khi đo thật: trần một lượt phải ≤ **nửa** tổng ngân
sách, không thì model chậm ăn hết giờ và hàng dự phòng không bao giờ tới lượt —
đúng ca đo được: gpt-oss-20b treo tiêu trọn 100s rồi request chết, trong khi
nemotron ngay sau đó trả lời trong 11s.

Sàng lọc lại toàn bộ model chat ngày 08/09 (1 lượt, trần 45s) cho kết quả ngược
với dự đoán: **gpt-oss-20b là model NVIDIA DUY NHẤT còn chạy được**
(9,7s, sửa đúng). nemotron-3-super, nemotron-3.5-lightning, deepseek-v4-flash,
kimi-k3, mistral-large-2, llama-3.1-nemotron-70b đều treo hoặc hỏng;
minimax-m3 trả 429. Nên đổi model NVIDIA không phải lời giải — nguồn dự phòng
thật sự là **Gemini** (client tự nhảy sang, xem `withProviderFallback` trong
index.html).

**29/09/2026 — kết luận "nemotron hỏng" ở trên là sai chẩn đoán.** Gọi thẳng
NVIDIA (không qua thang hạ cấp) thì nemotron-3-super/ultra trả lời trong 2–3s.
Chúng **không nhận `nvext.guided_json`** (400 "unknown field"). Thang cũ vẫn tụt
được tới `json_object`, nhưng ở nấc đó model bật suy nghĩ dài (21–31s, có lúc
treo), nên lượt nào cũng như hỏng. Thêm nấc `chat_template_kwargs.enable_thinking=false`
+ `json_object` thì super mất 3–6s, ultra 7–12s, cả hai bắt đúng lỗi chia thì.
Hàng dự phòng giờ là gpt-oss-20b → nemotron-3-super → nemotron-3-ultra.
deepseek-v4.1-flash, kimi-k3, gemma-4-31b, glm-5.3(-flash), nemotron-3.5-lightning
vẫn treo quá 75s. kimi-k2.6, nemotron-nano-3, mistral-large-2 trả 404 cho tài
khoản này, dù vẫn có trong `/v1/models`.

Ba thay đổi khác cùng đợt:
- **Chạy song song (hedge).** gpt-oss-20b đo cùng một câu: 4s / 6s / 15s / 48s.
  Đuôi dài là chuyện thường chứ không phải sự cố. Nên model chính chưa trả lời
  sau `HEDGE_MS` (15s chat, 40s hỏi nhanh) thì worker gọi luôn model kế, lấy
  kết quả về trước và huỷ phần kia. Tối đa 2 model chạy cùng lúc.
- **Nhớ model hỏng.** Model treo / 5xx / rác bị xếp xuống cuối hàng 5 phút
  (404/EOL: 60 phút, thua hedge vì chậm: 2 phút). Nhờ vậy request kế tiếp đi
  thẳng model đang khoẻ. Model không nhận `guided_json` được nhớ để bỏ qua các nấc guided.
- **Rác cũng đổi model.** Một model hết thang mà vẫn không ra JSON dùng được
  thì trước đây làm hỏng cả lượt. Giờ worker nhảy sang model kế. Đọc body cũng
  nằm trong hạn giờ (trước đây timer bị huỷ lúc có header nên `r.json()` có thể
  treo), và body 200 không phải JSON không còn làm worker ném exception.

Đo ngày 05/09/2026, thử cả hàng: `openai/gpt-oss-20b` và `nvidia/nemotron-3-super-120b-a12b`
đều bắt đúng lỗi chia thì quá khứ và trả JSON sạch; `moonshotai/kimi-k2.6` và
`nvidia/nemotron-nano-3-30b-a3b` trả 404, `mistralai/mistral-nemotron` lỗi 500,
`google/gemma-4-31b-it` lỗi kết nối inference.

Đo thử ngày 25/07/2026 (1 lượt chat, từ lúc gửi tới lúc có JSON hoàn chỉnh):

| Model | Thời gian | Kết quả |
|---|---|---|
| `qwen/qwen3-next-80b-a3b-instruct` ← mặc định | 8,6s | bắt lỗi đúng, câu tiếng Nhật tự nhiên |
| `nvidia/llama-3.3-nemotron-super-49b-v1.5` | 15,2s | đúng, chậm hơn |
| `meta/llama-3.3-70b-instruct` | — | `ResourceExhausted` — model này hay quá tải |

Model reasoning (dòng thinking / `deepseek-*-pro`) chạy được (worker tự bóc `<think>`) nhưng
chậm và tốn credit hơn hẳn. Model quá tải thì app báo "Model đang quá tải bên NVIDIA" —
chọn model khác trong ⚙️ Cài đặt AI là xong.

## Sửa prompt

⚠️ System prompt tồn tại ở **hai nơi**:
- `index.html` → `chatSystemPrompt()` — dùng cho đường đi Gemini
- `worker/nihongo-worker.js` → `systemPrompt()` — dùng cho đường đi NVIDIA

Sửa một bên thì phải sửa bên kia, rồi `wrangler deploy` lại worker.

## API

```
GET  /          → {ok:true}
GET  /models    → {models:[...], default:"..."}          (cache 1h)
POST /chat      → body {level:"n5"|"n4", lang?:"vi"|"en", model?:"...", messages:[{role:"user"|"bot", text:"..."}]}
                  trả  {check:{has_error,corrected,error_type,explain_vi}, reply, romaji, vi, model}
                  lỗi  {error:"…"} kèm HTTP 4xx/5xx
POST /ask       → body {level:"n5"|"n4", lang?:"vi"|"en", model?:"...", question:"…", deck?:"…"}   (tab ❓ Hỏi nhanh)
                  trả  {subject, verdict, corrected, corrected_romaji, corrected_vi,
                        answer_vi, points:[{point,detail}], examples:[{jp,romaji,vi}], caveat, model}
                  lỗi  {error:"…"} kèm HTTP 4xx/5xx
```

`/ask` là tra cứu chứ không phải tán gẫu nên đi tham số khác `/chat`: `temperature 0.2`,
`reasoning_effort: 'medium'`, `max_tokens 6000` — chậm hơn vài giây nhưng đúng hơn.
`question` cắt ở 400 ký tự, `deck` (vài thẻ liên quan client gửi kèm để ví dụ bám vốn từ
người học) cắt ở 600 và được đánh dấu là dữ liệu, không phải mệnh lệnh.

`lang` quyết định NGÔN NGỮ ĐẦU RA của các trường giải thích / dịch nghĩa (`explain_vi`,
`vi`, `why`, `answer_vi`, `corrected_vi`, `points[].detail`, `examples[].vi`) — tên trường
giữ nguyên `…_vi` để client cũ không phải đổi. Thiếu `lang` thì mặc định `vi`, nên worker
bản mới vẫn phục vụ được client bản cũ và ngược lại (client English + worker cũ → câu trả
lời vẫn ra tiếng Việt cho tới khi deploy lại).

⚠️ Worker đang chạy bản cũ thì `/ask` trả 404 và app báo *"Server chưa có tính năng Hỏi
nhanh"* — deploy lại là xong.

## Giữ đăng nhập Google lâu dài (refresh token)

Không cấu hình thì app vẫn đăng nhập được, nhưng token Google chỉ sống **1 giờ**:
mở lại app sau đó là phải bấm Đăng nhập lại. Cấu hình xong thì worker giữ hộ việc
đổi refresh token, app tự làm mới im lặng, không cần đăng nhập lại cho tới khi bấm
Đăng xuất.

1. Google Cloud Console → **APIs & Services → Credentials** → mở OAuth client
   `769453018538-lucpd…` → copy **Client secret**.
2. `wrangler secret put GOOGLE_CLIENT_SECRET` → dán secret → `wrangler deploy`.
   (`GOOGLE_CLIENT_ID` đã có sẵn trong `wrangler.toml`.)
3. **OAuth consent screen → Publishing status** phải là **In production**. Để ở
   *Testing* thì Google cho refresh token **hết hạn sau 7 ngày**. Dùng cá nhân
   (< 100 người) thì không cần xin verify. Google chỉ hiện thêm màn hình "app chưa
   được xác minh" lúc đăng nhập (bấm *Advanced → Go to…*).
4. Trong app: bấm Đăng xuất rồi Đăng nhập lại **một lần** để lấy refresh token.

Kiểm tra: `curl -X POST <worker>/auth/refresh -H 'Origin: https://thaole29.github.io' -d '{}'`
→ trả `400 bad_refresh_token` là đã cấu hình xong; trả `501 auth_not_configured` là chưa có secret.
