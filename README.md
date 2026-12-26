# AI image generator with Flask and FLUX

Type a sentence, get a picture. A small Flask app that sends your prompt to a [FLUX model on Replicate](https://replicate.com/bingbangboom-lab/flux-dreamscape), shows the image and lets you download it.

## Run it

```bash
pip install flask replicate
export REPLICATE_API_TOKEN=...      # Windows: set REPLICATE_API_TOKEN=...
python back.py
```

Then open <http://127.0.0.1:5000>.

You need your own [Replicate token](https://replicate.com/account/api-tokens). Set it in your environment first. Never write it in the code.

| File | Role |
|---|---|
| `back.py` | Two routes: the page, and `/run-model` |
| `templates/index.html` | The form, the picture and the animated background |

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
