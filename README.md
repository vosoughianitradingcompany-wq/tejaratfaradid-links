import qrcode

# لینک واقعی GitHub Pages
url = "https://vosoughianitradingcompany-wq.github.io/tejaratfaradid-links/tejaratfaradid.html"

# ساخت QR
img = qrcode.make(url)
img.save("qr_tejaratfaradid_real.png")
