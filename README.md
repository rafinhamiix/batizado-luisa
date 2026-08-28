import base64
from pathlib import Path

# Coloque a imagem do convite na mesma pasta deste script com o nome "convite.jpeg"
img_path = Path("convite.jpeg")

if img_path.exists():
    img_b64 = base64.b64encode(img_path.read_bytes()).decode("ascii")
    img_src = f"data:image/jpeg;base64,{img_b64}"
else:
    print(
        "Aviso: 'convite.jpeg' não encontrada. O HTML será gerado sem a foto."
    )
    img_src = ""

html = f"""<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Confirmação de Presença — Batizado da Luísa</title>
<meta name="description" content="Confirmação de presença para o batizado de Luísa Andrade Alves.">
<style>
:root{{--gold:#b89443;--ink:#4b4036}}
*{{box-sizing:border-box}}
body{{margin:0;background:linear-gradient(#fffdf8,#f3eadb);font-family:Georgia,"Times New Roman",serif;color:var(--ink);min-height:100vh}}
.page{{width:min(920px,94vw);margin:24px auto 40px;background:#fffdf9;border:1px solid #d8c28b;border-radius:28px;overflow:hidden;box-shadow:0 18px 55px #6b51251c}}
.top{{padding:16px 16px 0}}
.invite{{width:100%;display:block;border-radius:20px;border:1px solid #d8c28b}}
.content{{padding:28px 26px 36px;text-align:center}}
.ornament{{color:var(--gold);font-size:24px;letter-spacing:8px}}
h1{{font-size:clamp(30px,6vw,48px);font-weight:normal;color:var(--gold);margin:5px 0}}
.subtitle{{font-size:17px;line-height:1.6;max-width:650px;margin:0 auto 22px}}
.card{{max-width:620px;margin:auto;padding:22px;border:1px solid #d8c28b;border-radius:22px;background:#fffaf0}}
.date{{font-size:18px;margin-bottom:15px}}
.whatsapp{{display:block;margin-top:20px;padding:16px 14px;border-radius:14px;background:linear-gradient(135deg,#b89443,#d0b56d);color:white;font-size:17px;font-weight:bold;text-decoration:none;box-shadow:0 8px 20px #966f271f}}
.note{{font-size:13px;opacity:.75;margin-top:12px;line-height:1.5}}
.footer{{margin-top:24px;font-size:14px;line-height:1.6}}
.cross{{font-size:28px;color:var(--gold);margin-bottom:6px}}
</style>
</head>
<body>
<main class="page">
<div class="top">
{"<img class='invite' src='" + img_src + "' alt='Convite do batizado de Luísa Andrade Alves'>" if img_src else ""}
</div>
<section class="content">
<div class="ornament">✦ ✝ ✦</div>
<h1>Confirme sua presença</h1>
<p class="subtitle">
Será uma alegria celebrar este momento tão especial com você.
<br>Por favor, confirme sua presença no batizado de <strong>Luísa Andrade Alves</strong>.
</p>

<div class="card">
<div class="date"><strong>06 de setembro de 2026</strong> · 09:00</div>
<div><strong>Igreja Nossa Senhora da Conceição</strong></div>
<div style="margin-top:6px">Após a cerimônia, almoço na <strong>Chácara Oliveira</strong> — Caminho do Sítio do Quinto.</div>

<a class="whatsapp"
href="https://wa.me/5575999157913?text=Ol%C3%A1%21%20Confirmo%20minha%20presen%C3%A7a%20no%20batizado%20da%20Lu%C3%ADsa%20Andrade%20Alves.%0A%0AMeu%20nome%20%C3%A9%3A%20">
✓ Confirmar minha presença pelo WhatsApp
</a>

<div class="note">
Ao tocar no botão, o WhatsApp será aberto com uma mensagem pronta.
<br>Por favor, escreva seu nome após “Meu nome é:” e envie a mensagem.
<br><strong>Este convite corresponde a 1 pessoa.</strong>
</div>
</div>

<div class="footer">
<div class="cross">✝</div>
“Que este dia seja especial e cheio da presença de Deus em nossas vidas,<br>
iluminando seu caminho sempre com amor e bênçãos.”
<br><br>
<strong>Rafael de Jesus Alves &amp; Natalia Pereira Andrade</strong>
</div>
</section>
</main>
</body>
</html>"""

out = Path("confirmacao_batizado_luisa.html")
out.write_text(html, encoding="utf-8")
print(f"Arquivo gerado com sucesso em: {out.resolve()}")
